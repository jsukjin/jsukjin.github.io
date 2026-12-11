---
title: Probe Advanced 경로 계산 원리
author: KurtJang
tags:
  - Blog
  - "#Programming"
  - "#SteamAudio"
  - "#CPP"
date: 2026-12-11
draft: "False"
description: Steam Audio probe 기반 pathing이 벽 뒤 소리를 bake와 실시간으로 나눠 계산하는 과정을 코드와 함께 정리한다.
---

# 1. Introduction

이 글은 Steam Audio의 probe 기반 pathing이 **벽 뒤에서 오는 소리**를 어떻게 계산하는지 정리한다. 대상 독자는 C++ 코드를 조금 읽을 수 있는 오디오·게임 개발자다.

읽고 나면 다음을 설명할 수 있어야 한다.

- bake와 실시간 계산이 왜 나뉘는지
- 가시성 그래프, Dijkstra, 경로 압축이 어떤 순서로 이어지는지
- 꺾인 각도가 어떻게 대역별 EQ가 되는지

> [!info] 선수 지식
> pathing 전체 구조는 [[core_06_pathing_overview|Pathing 개요]]를 먼저 읽었다고 가정한다. probe 자체는 [[core_probe_batch|ProbeBatch]]와 [[core_probe_generator|ProbeGenerator]]를 참고한다.

## 1.1 문제: 벽을 돌아오는 소리

게임에서 음원(source)과 청자(listener) 사이에 벽이 있다고 하자.

![[probe_advanced_01_wall_diffraction.svg|760]]

직선 경로는 벽에 막힌다. 그러나 현실에서는 문(틈)의 모서리에서 소리가 꺾여 들어온다. 이때 들리는 소리는 다음과 같이 달라진다.

- **소리가 문 방향에서 들린다**: 마지막으로 꺾인 곳이 사실상 음원처럼 보인다.
- **직선 거리보다 더 멀리서 온 것처럼 작다**: 돌아온 경로가 더 길다.
- **고음이 더 깎인다**: 많이 꺾일수록 짧은 파장(고주파)이 더 약해진다 (회절).

> [!warning] 실시간 계산이 어려운 이유
> 벽을 돌아가는 최단 경로를 매 프레임, 수백 개 음원에 대해 지오메트리에서 직접 계산하면 비싸다. 최단 경로는 그래프 탐색 문제이고, 장면이 복잡할수록 급격히 느려진다.

## 1.2 Bake와 Runtime으로 나누기

Steam Audio는 이 문제를 두 단계로 쪼갠다.

<strong style="color:#b3f594">Bake</strong>: 오프라인(에디터)에서 한 번 수행한다.
- 방 안에 **점(probe)**을 뿌린다.
- 서로 보이는 점끼리 잇는다.
- 모든 점 쌍의 최단 경로를 미리 계산해 저장한다.
- 비용은 크지만 한 번만 한다.

<strong style="color:#b3f594">Runtime</strong>: 실시간(매 프레임)으로 수행한다.
- source와 listener를 가장 가까운 probe에 붙인다.
- 저장된 경로를 표에서 조회한다.
- 거리, 꺾인 각도, 도착 방향만 소리 파라미터로 바꾼다.
- 이미 bake되어 있으므로 비용이 아주 작다.

![[probe_advanced_02_bake_runtime.svg|760]]

## 1.3 전체 흐름

```mermaid
flowchart LR
  subgraph BAKE["bake (오프라인)"]
    A["① probe 배치<br/>ProbeGenerator"] --> B["② 가시성 그래프<br/>ProbeVisibilityGraph<br/>(보이는 쌍만 간선)"]
    B --> C["③ 모든 쌍 최단경로<br/>PathFinder::findAllShortestPaths<br/>(Dijkstra)"]
    C --> D["④ 압축 저장<br/>BakedPathData<br/>SoundPath + n×n 참조표"]
  end
  subgraph RUN["실시간 (매 프레임)"]
    E["source/listener 위치"] --> F["가까운 probe 찾기<br/>ProbeNeighborhood"]
    F --> G["표 조회<br/>lookupShortestPath"]
    G --> H["합성<br/>SH 계수 / EQ / 방향 / 거리비"]
    H --> I["PathEffect<br/>EQ + Ambisonics + HRTF"]
  end
  D -. "저장된 데이터" .-> G
```

> [!tip] 핵심 한 줄
> 비싼 계산은 bake에서 끝내고, 실시간은 **표 조회와 합성**만 한다.

---

# 2. 자료구조 사전

이름과 역할을 먼저 익혀 두면 뒤의 코드가 쉽게 읽힌다. 괄호 안은 각 클래스가 정의된 파일 이름이다.

## 2.1 probe 자료

**Probe** (`probe.h`)
- `influence`(구: 중심 + 반경)를 가진다.
- 중심이 probe 위치이고, 반경은 이 probe가 영향을 주는 범위다.

**ProbeArray** (`probe.h`)
- `ProbeGenerator`가 만든 probe 목록이다.

**ProbeBatch** (`probe_batch.h`)
- probe들을 모은 단위다.
- baked data(경로 등)를 붙이는 그릇이며, 탐색용 `ProbeTree`를 가진다.

**ProbeTree** (`probe_tree.cpp`)
- "이 점을 영향 범위에 가진 probe들"을 빠르게 찾는 트리다.

**ProbeManager** (`probe_manager.cpp`)
- 여러 `ProbeBatch`를 묶어 한 점의 이웃 probe를 질의한다.

**ProbeNeighborhood** (`probe_batch.h`, `probe_manager.cpp`)
- 한 점(source 또는 listener)에 영향을 주는 probe들과 **가중치**를 담는다.

## 2.2 경로와 가시성

**ProbeVisibilityTester** (`path_visibility.cpp`)
- 두 probe가 서로 보이는지 ray로 판정한다.

**ProbeVisibilityGraph** (`path_visibility.cpp`)
- 인접 리스트다. `mAdjacent[i]`에 i와 보이는 probe들과 거리 비용이 들어간다.

**PathFinder** (`path_finder.cpp`)
- Dijkstra(전체 bake용)와 A*(실시간 재탐색용)를 구현한다.

**ProbePath** (`path_finder.h`)
- 한 경로의 **중간 probe 인덱스 목록**(`nodes`)이다. 시작과 끝 probe는 들어가지 않는다.

**SoundPath** (`path_data.h`)
- `ProbePath`를 압축한 요약이다. 첫/마지막 probe, 내부 거리, 내부 꺾임 합을 가진다.

**BakedPathData** (`path_data.cpp`)
- bake 결과다. 가시성 그래프, 고유 `SoundPath` 배열, n×n 참조표를 담는다.

**PathBaker** (`path_data.cpp:602`)
- bake를 구동하는 진입점이다.

## 2.3 실시간과 소리

**PathSimulator** (`path_simulator.cpp`)
- 실시간 `findPaths`를 담당한다.

**DeviationModel** (`deviation.cpp`)
- 꺾인 각도를 대역별 EQ 이득으로 바꾼다. 기본은 UTD 모델이다.

**PathEffect** (`path_effect.cpp:103`)
- EQ, Ambisonics, HRTF로 실제 오디오를 처리한다.

> [!tip] SoundPath는 ProbePath의 요약본이다
> 중간 probe 전체를 저장하지 않고 소리 계산에 필요한 숫자만 남긴다. 이것이 6장의 핵심이다.

---

# 3. Bake 1단계: probe 배치

probe를 어디에 둘지는 세 가지를 정해야 한다: **격자 간격(spacing)**, **바닥 위 높이(height)**, **영향 반경**.
`ProbeGenerator::generateProbes`는 두 타입을 지원한다 (`probe_generator.cpp:27`).

- `Centroid`: OBB 중심에 probe 한 개를 둔다. 영향 반경은 가장 짧은 반지름이다.
- `UniformFloor`: 바닥을 따라 일정 간격 격자로 둔다. pathing에서 쓰는 방식이다.

## 3.1 이론: UniformFloor가 하는 일

![[probe_advanced_03_floor_probes.svg|760]]

- 격자 칸 수는 `floor(크기/spacing)+1`이다. 남는 여백(`residual`)은 양쪽에 절반씩 나눠 끝이 딱 맞게 한다.
- 각 격자 칸에서 **아래로 ray**를 쏴 바닥을 찾는다. 바닥이 여러 층이면 층마다 probe가 생긴다.
- probe의 `influence.radius = spacing`이라 인접 probe의 영향 구가 겹쳐 빈틈이 없다.

> [!example] 손으로 확인
> 10 m × 10 m 상자, `spacing=1`, 평평한 바닥이면 `numProbesX = floor(10/1)+1 = 11`이다. 따라서 11 × 11 = 121개가 된다.

> [!tip] height가 필요한 이유
> 사람 귀 높이쯤(1.5 m)에 probe를 두어야 listener/source 높이와 시야(ray)가 자연스럽다. 바닥에 붙여 두면 바닥 요철에 ray가 걸려 가시성이 거짓으로 막힌다.

## 3.2 코드

```cpp title:probe_generator.cpp
// probe_generator.cpp:66  (일부 발췌)
void ProbeGenerator::generateUniformFloorProbes(const IScene& scene,
                                                const Matrix4x4f& obbTransform, // 단위 상자를 월드로 옮기는 변환
                                                float spacing, float height, ProbeArray& probes)
{
    // obbTransform 의 세 열 벡터 길이 = 상자의 월드 크기 (sx, sy, sz).
    auto sx = Vector3f(obbTransform(0, 0), obbTransform(1, 0), obbTransform(2, 0)).length();
    auto sy = Vector3f(obbTransform(0, 1), obbTransform(1, 1), obbTransform(2, 1)).length();
    auto sz = Vector3f(obbTransform(0, 2), obbTransform(1, 2), obbTransform(2, 2)).length();

    // 어느 축이든 크기가 0이면 만들 수 없으니 종료.
    if (sx < std::numeric_limits<float>::min() || sy < ... || sz < ...) return;

    // x, z 방향 격자 칸 수. spacing으로 나눠 내림하고 +1 (양 끝점 포함).
    auto numProbesX = static_cast<int>(floorf(sx / spacing)) + 1;
    auto numProbesZ = static_cast<int>(floorf(sz / spacing)) + 1;

    // 격자가 상자를 꽉 채우지 못하고 남는 길이. 양쪽에 절반씩 분배해 가운데 정렬.
    auto residualX = (sx - (numProbesX - 1) * spacing) / 2;
    auto residualZ = (sz - (numProbesZ - 1) * spacing) / 2;

    // "아래" 방향 = 상자의 -y 축을 월드로 변환한 단위 벡터. (회전된 상자도 처리)
    auto downVector4f = Vector4f(obbTransform * Vector4f(0, -1, 0, 0));   // w=0: 방향 벡터
    auto downVector = Vector3f::unitVector(Vector3f(downVector4f.x(), downVector4f.y(), downVector4f.z()));

    vector<Probe> _probes;
    for (auto i = 0; i < numProbesX; ++i)
        for (auto j = 0; j < numProbesZ; ++j)
        {
            // 단위 상자 좌표(-0.5..0.5)에서의 격자 위치. y=0.5 는 상자 "천장".
            auto xPos = -.5f + (i * spacing + residualX) / sx;
            auto yPos = .5f;
            auto zPos = -.5f + (j * spacing + residualZ) / sz;

            // 단위 상자 좌표 → 월드 좌표 (w=1: 위치 벡터)
            auto probePoint4f = Vector4f(obbTransform * Vector4f(xPos, yPos, zPos, 1));
            auto probePoint = Vector3f(probePoint4f.x(), probePoint4f.y(), probePoint4f.z());

            // 이 격자 칸의 천장에서 아래로 내려가며 바닥마다 probe 생성.
            computeFloorProbesBelow(scene, probePoint, downVector, obbTransform, spacing, height, _probes);
        }

    probes.probes.resize(_probes.size());
    memcpy(probes.probes.data(), _probes.data(), _probes.size() * sizeof(Probe));
}
```

```cpp title:probe_generator.cpp
// probe_generator.cpp:112  computeFloorProbesBelow
auto currentOrigin = origin;                         // ray 시작점 (천장)
auto sy = ...length();                                // 상자 높이
auto distanceFromFloor = sy;                          // 아직 내려갈 수 있는 거리

while (distanceFromFloor > .0f)
{
    Ray downwardRay{ currentOrigin, downVector };

    // 최소 거리=height, 최대 거리=남은거리+height 로 가장 가까운 충돌 탐색.
    // (minDistance=height 라서 "바닥 위 height" 안쪽 지오메트리는 무시 → 천장/가구 위 등 처리)
    auto floorHit = scene.closestHit(downwardRay, height, distanceFromFloor + height);
    if (!floorHit.isValid()) break;                   // 더 이상 바닥이 없다 → 종료

    // 충돌 거리에서 height 만큼 덜 내려와 → "바닥 위 height" 지점.
    auto probeLocalPos = currentOrigin + downVector * (floorHit.distance - height);

    Probe probe;
    probe.influence.center = probeLocalPos;           // probe 위치
    probe.influence.radius = spacing;                 // 영향 반경 = 격자 간격
    probes.push_back(probe);

    // 같은 바닥을 또 맞히지 않도록 살짝(kDownwardOffset=0.01) 더 내려서 다음 층을 찾는다.
    currentOrigin += downVector * (floorHit.distance + kDownwardOffset);
    distanceFromFloor -= (floorHit.distance + kDownwardOffset);
}
```

---

# 4. Bake 2단계: 가시성 그래프

## 4.1 이론: 간선과 가시성 판정

두 probe가 **서로 보이면** 소리가 한 번에 건너갈 수 있다. 이것을 **간선(edge)**으로 잇는다. 간선의 **비용은 두 probe 사이 거리**다. 이렇게 만든 그래프 위의 최단 경로가 곧 소리가 돌아가는 길이다.

probe 쌍 (i, j), i > j에 대해 다음 순서로 판정한다.

1. 너무 멀면 보지도 않고 탈락시킨다. (`areProbesTooFar`, 속도 최적화)
2. 보이는지 확인한다. `scene.isOccluded(Pi, Pj) == false`이면 보인다. (`areProbesVisible`)
3. 보이면 간선을 만든다. 비용은 `|Pi - Pj|`다.
4. 마지막에 대칭을 완성한다. i→j가 있으면 j→i도 추가한다.

가시성 판정에는 두 모드가 있다.

**점-대-점 모드**
- 조건: `numSamples == 1` 또는 `radius == 0`
- probe 중심끼리 ray를 한 번 쏜다.

**구 샘플링 모드**
- 조건: `numSamples > 1`이고 `radius > 0`
- 각 probe를 반지름 `radius`의 구로 보고, 구 안 샘플 N개씩 N×N번 ray를 쏜다.
- 보이는 비율이 `threshold` 이상이면 보인다고 본다.

> [!info] 두 모드를 고르는 기준
> 기본 설정은 점-대-점이다. 벽 끝을 살짝 스치는 쌍처럼 경계에 걸린 경우를 더 관대하게 보려면 구 샘플링을 쓴다. 대신 ray 수가 N×N배로 늘어난다.

## 4.2 코드

```cpp title:path_visibility.cpp
// path_visibility.cpp:50  areProbesVisible
bool ProbeVisibilityTester::areProbesVisible(const IScene& scene, const ProbeBatch& probes,
                                             int from, int to, float radius, float threshold) const
{
    auto fromProbe = probes[from].influence.center;       // 두 probe의 중심
    auto toProbe   = probes[to].influence.center;

    // mSamples 는 numSamples>1 일 때만 채워진다 (생성자 :36). numSamples==1 이면 size 0.
    if (mSamples.size(0) > 0 && radius > 0.0f)
    {
        auto numVisibleSamples = 0;

        for (auto i = 0u; i < mSamples.size(0); ++i)
        {
            // 단위 구 안 샘플 i 를 from 구(중심 fromProbe, 반지름 radius)로 변환.
            auto fromSample = Sampling::transformSphereVolumeSample(mSamples[i], Sphere(fromProbe, radius));
            if (scene.isOccluded(fromProbe, fromSample)) continue;   // 샘플이 벽 속이면 무효

            for (auto j = 0u; j < mSamples.size(0); ++j)
            {
                auto toSample = Sampling::transformSphereVolumeSample(mSamples[j], Sphere(toProbe, radius));
                if (scene.isOccluded(toProbe, toSample)) continue;

                // 두 샘플 사이가 뚫려 있으면 "보이는 샘플 쌍" +1
                if (!scene.isOccluded(fromSample, toSample))
                {
                    ++numVisibleSamples;
                    // 비율 = 보이는 쌍 수 / N  (N = 샘플 수, N×N 이 아님에 주의)
                    if ((float)numVisibleSamples / (float)mSamples.size(0) >= threshold)
                        return true;                                  // 임계 넘으면 즉시 true
                }
            }
        }
        return false;
    }
    else
    {
        // 점-대-점: 중심끼리 ray 1번. 막히지 않았으면 보임.
        return (!scene.isOccluded(fromProbe, toProbe));
    }
}
```

```cpp title:path_visibility.cpp
// path_visibility.cpp:95  areProbesTooFar
auto d = Vector3f(probes[from].influence.center - probes[to].influence.center);
if (mAsymmetricVisRange)                        // 높이 차이는 거리에서 제외(층 간 비대칭)
    d -= Vector3f::dot(d, mDown) * mDown;       // d 에서 "아래" 성분을 빼 수평 거리만 남김
return (d.length() > visRange);                 // 수평 거리가 visRange 초과면 "너무 멀다"
```

```cpp title:path_visibility.cpp
// path_visibility.cpp:115  ProbeVisibilityGraph 생성자 (핵심 루프 발췌)
mAdjacent(probes.numProbes()),  // 인접 리스트: probe마다 vector<{index, cost}>

// probe i 마다 job 하나 (여러 스레드가 서로 다른 행 i 를 처리 → 같은 행을 동시에 건드리지 않음)
for (auto i = firstProbeThisJob; i < firstProbeThisJob + numProbesThisJob; i++)
{
    for (auto j = 0; j < i; ++j)                                  // i > j 인 쌍만 검사 (절반)
    {
        if (visTester.areProbesTooFar(probes, i, j, visRange)) continue;      // ① 거리 컷
        if (!visTester.areProbesVisible(scene, probes, i, j, radius, threshold)) continue;  // ② ray

        auto cost = (probes[i].influence.center - probes[j].influence.center).length();
        mAdjacent[i].push_back(AdjacencyListEntry{j, cost});      // ③ i → j 간선 (아직 한 방향)
    }

    // 마지막으로 끝나는 job 이 "대칭 완성": i→j 가 있으면 j→i 도 추가
    if (std::atomic_fetch_sub_explicit(&mNumJobsRemaining, 1, ...) == 1)
        for (auto i = 0; i < probes.numProbes(); i++)
            for (const auto& entry : mAdjacent[i])
                mAdjacent[entry.index].push_back(AdjacencyListEntry{i, entry.cost});   // ④
}
```

## 4.3 하네스 장면의 그래프

아래는 손으로 계산 가능한 probe 6개와 벽 1개로 만든 하네스 장면이다. 벽은 x∈[-0.1, 0.1], z∈[-4, 0]이다.

![[probe_advanced_04_visibility_graph.svg|760]]

확인된 간선은 12개다. `CHECK(graph.hasEdge(...))`로 검증했다.

**같은 기둥 + 가까운 쌍**
- Q0–Q1 (3), Q1–Q2 (2), Q0–Q2 (5)
- Q3–Q4 (2), Q4–Q5 (3), Q3–Q5 (5)

**벽 끝(z=0) 위를 지나는 쌍**
- Q1–Q4 (4), Q2–Q3 (4)
- Q1–Q3 (4.472), Q2–Q4 (4.472)
- Q0–Q3 (6.403), Q2–Q5 (6.403)

**막힌 쌍**
- Q0–Q5, Q0–Q4, Q1–Q5

> [!warning] 손계산 함정
> Q0(-2,-2)→Q3(2,3) 직선은 x=0에서 z=0.5라서 **벽 끝(z=0)을 살짝 비켜 지나간다. 따라서 보인다.** 처음 이 장면을 손으로 계산할 때 틀린 부분이다. 디버거로 `areProbesVisible(i=3, j=0)`을 확인하면 `isOccluded=false`다.

---

# 5. Bake 3단계: 모든 쌍의 최단 경로

## 5.1 이론: Dijkstra

그래프가 있으면 **모든 probe를 출발점으로 Dijkstra**를 돌려 부모 배열(parents)을 얻는다. 부모를 끝에서 거슬러 올라가면 경로가 된다.

```text
의사코드 (Dijkstra, 출발 s)
  cost[s]=0, 나머지 ∞,  parent[*]=-1
  우선순위 큐에 s 투입
  큐가 빌 때까지:
      u = cost 가장 작은 노드를 꺼냄
      u 의 이웃 v 마다:
          새 비용 = cost[u] + edge(u,v).cost
          (pathRange 초과면 버림)
          새 비용 < cost[v] 이면  cost[v] = 새 비용, parent[v] = u, 큐에 투입
  결과: parent 를 따라가면 s→v 최단 경로
```

## 5.2 코드

```cpp title:path_finder.cpp
// path_finder.cpp:43  PathFinder::findAllShortestPaths
// 입력: 시작 probe `start`.  출력: paths[i] = start→i 경로 (i = 0..n-1)

for (i = 0..n-1) { mParents[th][i] = -1;  mCosts[th][i] = INF; }   // 초기화
mCosts[th][start] = 0.0f;                                           // 시작점 비용 0
(우선순위 큐 비움)
mPriorityQueue[th].push({start, 0});

while (!queue.empty())
{
    auto u = queue.top().nodeIndex;     // 비용 최소 노드
    queue.pop();

    for (const auto& entry : visGraph.mAdjacent[u])      // u 와 보이는 모든 probe v
    {
        auto v = entry.index;
        auto newCost = mCosts[th][u] + entry.cost;       // start→u→v 의 총 거리

        if (newCost > pathRange) continue;               // 너무 먼 경로는 아예 버림 (저장 크기 절약)

        if (newCost < mCosts[th][v])                     // 더 짧은 길을 찾았다
        {
            mCosts[th][v] = newCost;
            mParents[th][v] = u;                         // v 에 오는 마지막 직전 probe = u
            queue.push({v, newCost});
        }
    }
}

// 각 끝점 i 에 대해 부모를 거슬러 올라가 경로 복원
for (i = 0..n-1)
{
    paths[i].start = start;  paths[i].end = i;
    if (mParents[th][i] >= 0)                            // 부모가 있으면 도달 가능
    {
        paths[i].valid = true;
        auto parentIndex = mParents[th][i];
        while (parentIndex >= 0 && parentIndex != start) // 시작점에 닿으면 멈춤 (시작점은 nodes 에 안 넣음)
        {
            paths[i].nodes.push_back(parentIndex);       // 끝 쪽에서 시작 쪽 순서로 쌓임
            parentIndex = mParents[th][parentIndex];
        }
        std::reverse(paths[i].nodes.begin(), paths[i].nodes.end());   // 시작→끝 순서로 뒤집기
    }
    else paths[i].valid = false;                         // 부모 없음 = 도달 불가
}
```

> [!note] nodes에는 양 끝 probe가 들어가지 않는다
> `nodes`는 중간 probe만 담는다. 바로 보이는 쌍이면 `nodes`가 비고 `valid=true`가 되며, 이것이 "직접 경로"다.

## 5.3 하네스 추적 (출발 Q5)

`BakedPathData`는 `j<i` 쌍만 저장하므로(6장) 출발 Q5 행에서 Q0까지가 핵심이다.

1. **초기**: cost[Q5]=0.
2. **Q5 이웃**: Q4=3, Q3=5, Q2=6.403. parent는 Q4, Q3, Q2 모두 Q5다.
3. **꺼낸 Q4(3)**: Q1=3+4=**7**. Q3는 3+2=5로 동률이라 갱신되지 않는다. Q2는 3+4.472=7.47이라 6.403보다 크다.
4. **꺼낸 Q3(5)**: Q2는 5+4=9, Q1은 9.47이라 모두 더 크다.
5. **꺼낸 Q2(6.403)**: Q0=6.403+5=11.403(임시). Q1은 8.4라 7보다 크다.
6. **꺼낸 Q1(7)**: Q0=7+3=**10**으로 갱신한다(11.403보다 작다). parent[Q0]=Q1.

최종 parents는 `Q4←Q5, Q3←Q5, Q2←Q5, Q1←Q4, Q0←Q1`이다.

경로를 Q5→Q0으로 복원하면 parent[Q0]=Q1, parent[Q1]=Q4를 push하고, parent[Q4]=Q5(start)에서 멈춘다. 그다음 뒤집어 **nodes=[Q4, Q1]**, 총 거리는 **10**이다.

```text
Q5 ─3→ Q4 ─4→ Q1 ─3→ Q0         (Q5에서 Q0까지: 3 + 4 + 3 = 10)
```

> [!success] 확인된 값
> 하네스 테스트에서 Q0→Q5 길이 10과 편차 π를 확인했다.

---

# 6. Bake 4단계: 경로를 압축해 저장

## 6.1 왜 압축하는가

probe가 n개면 경로는 n²개다. 매번 `nodes` 배열을 모두 저장하면 용량이 폭발한다. 그런데 소리 계산에 실제로 필요한 것은 몇 개의 숫자뿐이다.

- **총 거리**: `distanceInternal`과 양 끝 구간을 합친 값. 감쇠, 지연, 가상 음원 거리에 쓴다.
- **꺾인 각 합**: `deviationInternal`과 양 끝 각도. 회절 EQ에 쓴다.
- **마지막 probe**: 소리가 어느 방향에서 들어오는지 알려 준다.
- **양 끝 근처 probe**: `firstProbe`, `probeAfterFirst`, `probeBeforeLast`. 끝 쪽 꺾임을 실시간 위치로 계산하려고 남긴다.

> [!tip] SoundPath의 설계
> **가운데 부분은 미리 합쳐 두고, 양 끝은 실시간 위치에 따라 달라지므로 따로 남겨 둔 것**이다.

## 6.2 SoundPath 생성자

```cpp title:path_data.cpp
// path_data.cpp:27  SoundPath(const ProbePath& probePath, const ProbeBatch& probes)
if (probePath.valid)
{
    if (probePath.nodes.empty())
    {
        direct = true;                          // 중간 probe 없음 = 서로 바로 보임
    }
    else
    {
        firstProbe = probePath.nodes.front();   // 시작점에서 처음 만나는 중간 probe
        lastProbe  = probePath.nodes.back();    // 끝점에 가장 가까운 중간 probe

        if (probePath.nodes.size() >= 2)        // 중간 probe가 2개 이상이면
        {
            probeAfterFirst  = probePath.nodes[1];                          // 첫 probe의 다음
            probeBeforeLast  = probePath.nodes[probePath.nodes.size() - 2]; // 마지막 probe의 직전
        }

        // 내부 거리: 중간 probe 들 사이 거리의 합 (start→first, last→end 구간은 제외)
        for (auto i = 1u; i < nodes.size(); ++i)
            distanceInternal += (center[nodes[i]] - center[nodes[i-1]]).length();

        // 내부 꺾임: "양 끝이 아닌" 중간 probe 에서 꺾인 각도들의 합.
        // i = 1 .. size-2 (즉 nodes[1] .. nodes[size-2])
        for (auto i = 1u; i < nodes.size() - 1; ++i)
        {
            auto prevDir = unit(center[nodes[i]]   - center[nodes[i-1]]);   // 들어오는 방향
            auto nextDir = unit(center[nodes[i+1]] - center[nodes[i]]);     // 나가는 방향
            deviationInternal += angleBetween(prevDir, nextDir);            // 꺾인 각(라디안)
        }
    }
}
```

> [!warning] 미묘한 점
> `nodes`가 1~2개이면 `deviationInternal`은 **0**이다. 내부 구간에 "양 끝이 아닌" probe가 없기 때문이다. 그러면 꺾임은 어디서 더할까? 실시간 `deviation()`이 **양 끝 각도**를 더한다. 하네스(`nodes=[Q4,Q1]`)에서는 `distanceInternal=4`, `deviationInternal=0`이다.

## 6.3 실시간에 끝 각도를 더하는 deviation()

```cpp title:path_data.cpp
// path_data.cpp:107  SoundPath::deviation(probes, start, end)
auto result = deviationInternal;             // 미리 계산된 내부 꺾임
if (!direct)
{
    if (probeAfterFirst < 0 && probeBeforeLast < 0)
    {
        // 중간 probe가 정확히 1개: first == last. 한 점에서 한 번 꺾임.
        prevDir = unit(center[firstProbe] - center[start]);   // start → first
        nextDir = unit(center[end]        - center[firstProbe]); // first → end
        result += angle(prevDir, nextDir);
    }
    else
    {
        if (probeAfterFirst >= 0)         // 시작 쪽 꺾임: start → first → afterFirst
            result += angle(unit(first - start), unit(afterFirst - first));
        if (probeBeforeLast >= 0)         // 끝 쪽 꺾임: beforeLast → last → end
            result += angle(unit(last - beforeLast), unit(end - last));
    }
}
return result;
```

**하네스 검증 (start=Q5, end=Q0, nodes=[Q4, Q1])**

- **Q4 (첫 probe)**: 들어오는 방향 Q5→Q4 = (0,0,+1), 나가는 방향 Q4→Q1 = (-1,0,0). 90° = π/2.
- **Q1 (마지막 probe)**: 들어오는 방향 Q4→Q1 = (-1,0,0), 나가는 방향 Q1→Q0 = (0,0,-1). 90° = π/2.
- **합**: π = 3.14159 (테스트에서 확인).

## 6.4 중복 제거와 n×n 참조표

![[probe_advanced_05_path_compression.svg|760]]

`BakedPathData` 생성자(`path_data.cpp:259~377`)는 다음 순서로 진행한다.

1. **대칭 절반만 남긴다.** j>i 쌍은 버린다. 경로 i→j와 j→i는 같은 길의 역방향이다.
2. **사전식 정렬한다.** 전체 경로를 정렬하면 같은 경로가 이웃하게 모인다.
3. **고유 경로만 저장한다.** 이웃 항목이 같은지 비교해 고유 `SoundPath`만 `uniqueSoundPaths`에 넣는다. `mBakedPathRefs[start][end].index`에는 고유 경로 번호를 기록한다.

```cpp title:path_data.cpp
// (1) 대칭이라 j>i 쌍은 버린다. (경로 i→j 와 j→i 는 같은 길의 역방향)
for i: for (j = i+1..) probePaths[i][j] = invalidProbePath;

// (2) 전체 경로를 사전식 정렬 → 같은 경로가 이웃하게 모인다.
std::sort(probePaths.flatData(), ..., compareProbePaths);

// (3) 이웃한 항목이 같은지 비교해 "고유 SoundPath" 만 uniqueSoundPaths 에 push.
//     그리고 mBakedPathRefs[start][end].index = (고유 경로 번호) 로 기록.
//     → 같은 모양의 경로 수천 개가 SoundPath 하나를 공유한다.
mUniqueBakedPaths.resize(uniqueSoundPaths.size());
memcpy(...);
```

> [!tip] 결과
> 참조표는 n×n이지만 실제로 담는 `SoundPath`는 k개뿐이다. 보통 k ≪ n²다. 같은 모양의 경로 수천 개가 `SoundPath` 하나를 공유한다.

## 6.5 조회: lookupShortestPath

```cpp title:path_data.cpp
// path_data.cpp:431
SoundPath BakedPathData::lookupShortestPath(int start, int end, ProbePath* probePath) const
{
    SoundPath soundPath;
    if (start < end)
    {
        // 표에는 [큰 인덱스][작은 인덱스] 만 있다 → 순서를 뒤집어 읽고
        soundPath = mUniqueBakedPaths[mBakedPathRefs[end][start].index];
        // 경로 방향이 반대가 되었으니 first/last, afterFirst/beforeLast 도 서로 교환.
        std::swap(soundPath.firstProbe, soundPath.lastProbe);
        std::swap(soundPath.probeAfterFirst, soundPath.probeBeforeLast);
    }
    else
    {
        soundPath = mUniqueBakedPaths[mBakedPathRefs[start][end].index];
    }
    if (probePath) reconstructProbePath(start, end, soundPath, *probePath);   // 필요하면 nodes 복원
    return soundPath;
}
```

> [!success] 실시간 조회가 빠른 이유
> 배열을 두 번 읽고, 필요하면 필드 두 쌍을 교환하는 것이 전부다. 따라서 조회는 O(1)이다.

---

# 7. 실시간: findPaths

## 7.1 전체 흐름

```mermaid
flowchart TD
  S["findPaths(source, listener, ...)"] --> Q{"source↔listener 직선이<br/>막혔는가?<br/>scene.isOccluded"}
  Q -- "안 막힘" --> D["직접 경로 1개<br/>(direct, 가중치 1)"]
  Q -- "막힘" --> V{"source/listener 근처에<br/>유효 probe가 있는가?"}
  V -- "없음" --> R["return false"]
  V -- "있음" --> P["source probe: 가장 가까운 1개<br/>listener probes: 영향 범위 안 최대 8개"]
  P --> L["각 listener probe마다<br/>lookupShortestPath(srcProbe, lisProbe)"]
  L --> X{"검증/대체경로 옵션"}
  X --> M["합성: SH 계수 / EQ / 평균 방향 / 거리비"]
  D --> M
```

## 7.2 코드

```cpp title:path_simulator.cpp
// path_simulator.cpp:125
bool PathSimulator::findPaths(const Vector3f& source, const Vector3f& listener, const IScene& scene,
                              const ProbeBatch& probes,
                              const ProbeNeighborhood& sourceProbes, const ProbeNeighborhood& listenerProbes,
                              float radius, float threshold, float visRange, int order,
                              bool enableValidation, bool findAlternatePaths, bool simplifyPaths, bool realTimeVis,
                              float* eqGains, float* coeffs,
                              const DistanceAttenuationModel& distanceAttenuationModel,
                              const DeviationModel& deviationModel,
                              Vector3f* avgDirection, float* distanceRatio, float* totalDeviation,
                              ValidationRayVisualizationCallback validationRayVisualization, void* userData,
                              bool forceDirectOcclusion)
{
    const int kMaxPaths = 64;               // 한 번에 합성하는 경로 최대 수
    int numPaths = 0;
    SoundPath paths[kMaxPaths];             // 경로 요약들
    float pathWeights[kMaxPaths];           // 각 경로의 가중치
    int starts[kMaxPaths]; int ends[kMaxPaths];   // 각 경로의 (source probe, listener probe)

    if (scene.isOccluded(listener, source) || forceDirectOcclusion)   // ① 직선이 막혔나? (ray 1번)
    {
        if (sourceProbes.hasValidProbes() && listenerProbes.hasValidProbes())
        {
            // 이 ProbeBatch 에 pathing 데이터가 구워져 있는지 확인
            BakedDataIdentifier identifier;
            identifier.variation = BakedDataVariation::Dynamic;
            identifier.type = BakedDataType::Pathing;

            if (probes.hasData(identifier))
            {
                const auto& bakedPathData = static_cast<const BakedPathData&>(probes[identifier]);

                if (sEnablePathsFromAllSourceProbes)        // 옵션: source 쪽 이웃 probe 전부 사용
                    for (i in sourceProbes)  findPathsFromSourceProbe(... i, sourceProbes.weights[i] ...);
                else                                        // 기본: 가장 가까운 source probe 1개, 가중치 1
                    findPathsFromSourceProbe(... sourceProbes.findNearest(source), 1.0f ...);
            }
        }
        else return false;                                  // source/listener 근처에 probe 없음 → 실패
    }
    else
    {
        // ② 직선이 뚫려 있음: probe 경로 필요 없이 "직접 경로" 1개 (starts/ends = -1 로 표시)
        SoundPath directPath; directPath.direct = true;
        paths[numPaths] = directPath; pathWeights[numPaths] = 1.0f;
        starts[numPaths] = -1; ends[numPaths] = -1; ++numPaths;
    }

    // ③ 경로들을 합성: 각각 SH 계수 / EQ / 방향 / 거리비
    calcAmbisonicsCoeffsForPaths(...);      // :367
    calcEQForPaths(...);                    // :414
    calcAverageDirectionForPaths(...);      // :494
    calcDistanceRatioForPaths(...);         // :539
    return true;
}
```

> [!note] 직접 경로면 EQ는 1이다
> 회절 EQ는 직선이 막힌 경우에만 생긴다. `calcEQForPaths`의 `else` 분기가 `eqGains += weight`를 수행한다.

## 7.3 이웃 probe 찾기: ProbeNeighborhood

한 점(source 또는 listener)에 대해 그 점을 영향 범위에 가진 probe들을 모은다. 세 단계로 걸러지고 가중치가 붙는다.

1. **getInfluencingProbes**: probe의 influence(구) 안에 점이 들어 있는 probe를 최대 8개 찾는다. `ProbeTree`로 빠르게 탐색한다. (`probe_tree.cpp:135`)
2. **checkOcclusion**: 점에서 probe 중심으로 ray를 쏜다. 막히면(벽 너머) 그 probe를 제외한다. (`probe_manager.cpp:51`)
3. **calcWeights**: 가중치는 `w_i = (1/(거리_i + 1e-4)) / Σ(1/(거리_j + 1e-4))`다. 가까울수록 크고, 합은 1이다. (`probe_manager.cpp:119`)

```cpp title:probe_tree.cpp
// probe_tree.cpp:135  getInfluencingProbes (발췌, 이해용)
// 이진 트리를 내려가며 point 를 포함하는 박스만 탐색, 잎에서 influence 구가 point 를 포함하면 채택.
// 채택된 개수가 maxInfluencingProbes(8)에 도달하면 중단.
if (node->box.contains(point))
{
    if (node->isLeaf())
    {
        if (probes[node->getProbeIndex()].influence.contains(point))   // 구 안?
        {
            probeIndices[numInfluencingProbes++] = node->getProbeIndex();
            if (numInfluencingProbes >= maxInfluencingProbes) break;
        }
    }
    else { /* 가까운 자식부터 탐색, 먼 자식은 스택에 */ }
}
```

```cpp title:probe_manager.cpp
// probe_manager.cpp:51  checkOcclusion  (줄 단위)
for (i = 0, j = 0; i < nProbes; ++i)
    if (batches[i] && probeIndices[i] >= 0)                      // 유효한 이웃만
    {
        Vector3f dir = center(probe) - point;                    // point → probe 중심
        rays[j] = { point, unit(dir) };                          // ray 시작점/방향
        minDistances[j] = 0.0f;  maxDistances[j] = dir.length(); // 길이 = probe까지 거리
        rayMapping[j] = i;                                       // ray j 가 어느 이웃 i 인지 기억
        ++j;
    }
scene.anyHits(nValidProbes, rays, minDistances, maxDistances, isOccluded);   // 한꺼번에 ray 발사

for (j...) if (isOccluded[j]) { batches[rayMapping[j]] = nullptr; probeIndices[rayMapping[j]] = -1; }  // 막힌 probe 제거
```

```cpp title:probe_manager.cpp
// probe_manager.cpp:119  calcWeights  (줄 단위)
float totalWeight = 0.0f;
for (i...) if (유효)
{
    // 가까울수록 큰 값. +1e-4 는 거리 0 일 때 0으로 나누는 것을 막는다.
    weights[i] = 1.0f / ((point - center(probe i)).length() + 1e-4f);
    totalWeight += weights[i];
}
for (i...) if (유효) weights[i] /= totalWeight;      // 합이 1 이 되도록 정규화
```

> [!warning] 영벡터 방향 주의
> `unit(dir)`는 `dir`이 영벡터면 NaN이 된다. 점이 probe 중심과 **정확히** 같으면 안 된다. 하네스에서 source/listener를 probe 중심에서 0.1 m 어긋나게 둔 이유가 이것이다.

## 7.4 source probe → listener probe 경로 조회

```cpp title:path_simulator.cpp
// path_simulator.cpp:217  findPathsFromSourceProbe
// source probe 하나에서, 각 listener 이웃 probe 로의 경로를 모은다.
for (i in listenerProbes)
    findPathsFromSourceProbeToListenerProbe(..., sourceProbeIndex, sourceProbeWeight, i, ...);

// path_simulator.cpp:253  findPathsFromSourceProbeToListenerProbe (핵심 줄)
soundPath = bakedPathData.lookupShortestPath(sourceProbeIndex, listenerProbeIndex, nullptr);   // O(1) 표 조회
if (soundPath.isValid())
{
    // (옵션) 경로가 동적 물체로 막혔는지 구간마다 ray 로 재검증
    if (isPathOccluded(soundPath, scene, probes, radius, threshold, sourceProbeIndex, listenerProbeIndex, ...))
        if (findAlternatePaths) tryRealTime = true;         // 막혔으면 대체 경로를 실시간 탐색
}
if (tryRealTime)
{
    // A* 실시간 재탐색 (가시성 그래프 위에서, 필요 시 매 간선을 다시 ray 로 확인)
    probePath = mPathFinder.findShortestPath(scene, probes, bakedPathData.visGraph(), mVisTester,
                                             sourceProbeIndex, listenerProbeIndex, radius, threshold, visRange,
                                             simplifyPaths, realTimeVis);
    soundPath = SoundPath(probePath, probes);               // 새 경로도 같은 요약 형식으로
}
if (soundPath.isValid())
{
    paths[numPaths]      = soundPath;
    pathWeights[numPaths]= sourceProbeWeight * listenerProbes.weights[listenerProbeNeighborhoodIndex];  // 두 가중치의 곱
    starts[numPaths] = sourceProbeIndex;  ends[numPaths] = listenerProbeIndex;  ++numPaths;
}
```

## 7.5 실시간 옵션

실시간 계산에는 비용과 정확도를 고르는 옵션이 있다.

**enableValidation**
- baked 경로의 각 구간을 현재 지오메트리로 다시 ray 검증한다.
- 비용: ray 수가 경로 길이에 비례한다.

**findAlternatePaths**
- 검증에서 막히면 A*로 대체 경로를 찾는다. (`path_finder.cpp:120`)
- 비용: 큼.

**simplifyPaths**
- 중간 probe를 건너뛸 수 있으면 건너뛴다. (`simplifyPath`, `path_finder.cpp:210`)
- 비용: 보통.

**realTimeVis**
- A* 중 간선마다 ray로 가시성을 다시 확인한다.
- 비용: ray 수가 큼.

**sEnablePathsFromAllSourceProbes**
- source 이웃 probe 여러 개에서 출발한다.
- 비용: 경로 수가 N배가 된다.

> [!tip] 기본 설정의 비용
> 검증을 끄면 실시간은 **직선 차단 확인 ray 1번 + probe마다 이웃 occlusion ray 몇 번 + 표 조회**가 전부다.

---

# 8. 합성: 경로 → 소리 파라미터

입력은 다음과 같다. source는 Q0 근처, listener는 Q5 근처다.

```text
source   = (-2, 1.5, -1.9)   [Q0 근처]
listener = ( 2.1, 1.5, -2)   [Q5 근처]
경로 1개: start=Q0, end=Q5, SoundPath{first=Q1, last=Q4, direct=false}
가중치 = 1.0 × 1.0 = 1
```

## 8.1 SH(Ambisonics) 계수: 어느 방향에서 얼마나 크게 오나

```cpp title:path_simulator.cpp
// path_simulator.cpp:367  calcAmbisonicsCoeffsForPaths (경로당)
virtualSource = path.toVirtualSource(probes, start, end);   // 가상 음원 위치 (아래 그림)
distance      = (virtualSource - center(end probe)).length();   // = 경로 총 길이
distanceAttenuation = model.evaluate(distance);              // 기본: 1 / max(distance, minDistance)
gain          = weight * distanceAttenuation;
direction     = unit(virtualSource - listener);              // listener 에서 본 방향
SphericalHarmonics::projectSinglePointAndUpdate(direction, order, gain, coeffs);  // 이 방향으로 SH 투영
```

![[probe_advanced_06_virtual_source.svg|760]]

가상 음원은 소리를 "마지막 구간의 연장선 위, 총 경로 길이만큼 떨어진 한 점"에서 온 것으로 간주한다.

```cpp title:path_data.cpp
// path_data.cpp:159  toVirtualSource(probes, start, end)  (non-direct)
auto totalDistance = distance(probes, start, end);                       // distInternal + 양 끝 구간 = 10
auto direction = unit(center[lastProbe] - center[end]);                  // end 에서 lastProbe 로 향하는 단위벡터
return center[end] + totalDistance * direction;                          // 그 방향으로 총 길이만큼
```

**하네스 실제값**
- 가상 음원: V = Q5 + 10×(0,0,1) = (2, 1.5, 8)
- 방향: listener가 (2.1, 1.5, -2)이므로 (-0.1, 0, 10)을 정규화한 (-0.01, 0, 0.99995)다. 테스트에서 `avgDirection.z() = 0.99995`를 확인했다.
- SH DC 항: gain × Y₀₀ = (1/10) × 0.28209 = 0.02821. 테스트에서 `coeffs[0] = 0.02821`을 확인했다.

> [!note] 거리 기준이 두 가지다
> SH 계수는 probe 중심 기준 거리(10)를 쓴다. 거리비(8.3)는 source 실제 위치 기준 거리(9.9)를 쓴다. 두 값이 살짝 다른 것은 코드의 의도된 근사다.

## 8.2 EQ: 얼마나 먹먹해지나 (회절)

```cpp title:path_simulator.cpp
// path_simulator.cpp:414  calcEQForPaths (경로당, probe 경로인 경우)
// 1) 총 꺾인 각 (이 값이 회절의 입력)
float dev = max(1e-8f, path.deviation(probes, start, end));        // 하네스: π

// 2) 대역별 UTD 값: 각도 dev 일 때와 "각도≈0" 일 때
calcDeviationTerm(dev,   deviationModel, deviationTerm);           // D(dev, band)
calcDeviationTerm(1e-8f, deviationModel, deviationTermReference);  // D(≈0, band)

// 3) 기준 대비 비율 = "직선일 때보다 얼마나 약해졌나" (대역별)
for band: deviationTerm[band] /= deviationTermReference[band];

// 4) 최대 대역을 1 로 정규화하고(바닥 0.0625), 그 최대값은 overallGain 으로 분리
EQEffect::normalizeGains(deviationTerm, overallGain);              // eq_effect.cpp:154

// 5) 가중치를 곱해 합산
for band: eqGains[band] += weight * overallGain * deviationTerm[band];
```

**하네스 실제값** (각도 π, 3대역 = 0–800 Hz / 800–8000 Hz / 8000–22000 Hz)

- **저음**: 이득 0.5228 (−5.6 dB). 저음은 조금만 약해진다.
- **중음**: 이득 0.1961 (−14.1 dB).
- **고음**: 이득 0.1071 (−19.4 dB). **고음이 가장 많이 깎인다.**

비율은 1 : 0.375 : 0.205다. 직선(각도 0)이면 모두 1이다.

> [!note] 대역 수
> `Bands::kNumBands`는 기본 3이다. 옥타브 밴드 11개 모드는 실험 옵션이다. (`bands.h`)

## 8.3 평균 방향과 거리비

```cpp title:path_simulator.cpp
// (c) calcAverageDirectionForPaths (:494): 경로마다 unit(virtualSource - listener) 를
//     weight × 1/max(distance,1) 로 가중해 더한 뒤 정규화. → 마젠타 화살표(itest)로 표시됨.

// (d) calcDistanceRatioForPaths (:539)
//   pathDistance   = 가상음원까지 (source 기준): distInternal + |first−source| + |end−last|  = 4 + 2.9 + 3 = 9.9
//   directDistance = |source − center(end)|                                                = 4.00125
//   ratio = (둘 다 1 m 초과면) directDistance / pathDistance                                = 0.40417  (테스트 확인)
//   → "직선 거리 대비 얼마나 돌아가나" (1 이면 직선, 작을수록 많이 돌아감)
```

> [!info] 거리비의 의미
> 거리비는 1이면 직선이고, 작을수록 많이 돌아간 경로다. 하네스에서는 0.40417이다.

## 8.4 오디오로 변환: PathEffect

`PathEffect::apply` (`path_effect.cpp:103`)가 위 결과를 소리에 적용한다.

```text
mono 입력 ──► EQEffect(eqGains) ──► mEQBuffer
                                         │
SH 계수 ──► 청자 방향으로 회전 ──► (binaural 이면) HRTF 와 Legendre 가중 블렌딩 ──► OverlapAdd 컨볼루션 ──► 스테레오 출력
```

> [!note] itest의 거리 보정
> itest는 `shCoeffs[0]`으로 SH를 다시 정규화해서 거리 감쇠를 상쇄하는 코드를 추가로 갖는다. `itest_pathing.cpp`의 `distanceScale`을 보면 된다.

---

# 9. 회절 이론: 꺾인 각도가 EQ가 되는 과정 (UTD)

## 9.1 직관

파동은 모서리를 만나면 그림자 영역으로 휘어 들어간다. 이를 **회절**이라 한다. 휘는 정도는 **파장**에 달려 있다.

- **저음 (긴 파장, 수 m)**: 모서리를 쉽게 돌아 들어온다. 거의 깎이지 않는다.
- **고음 (짧은 파장, cm)**: 직진성이 강해 그림자 안으로 잘 못 들어온다. 많이 깎인다.
- **꺾이는 각이 클수록**: 그림자가 깊어져 모든 대역이 더 깎이고, 고음이 특히 더 깎인다.

## 9.2 UTD (Uniform Theory of Diffraction)

Steam Audio의 기본 `DeviationModel`은 Tsingos et al. (SIGGRAPH 2001)의 UTD 식을 쓴다. 코드에서 읽히는 모델링 선택은 다음과 같다.

- **`n = 2`**: 쐐기 지수다. 두께가 0인 얇은 칼날(half-plane) 모서리로 본다.
- **`alpha_i = 0`**: 입사각이다. 입사파가 한쪽 면을 스치듯 들어온다고 가정한다.
- **`alpha_d = alpha_i + π + angle`**: 회절각이다. 우리가 넘기는 꺾인 각(`angle`)이 들어가는 곳이다.
- **`L = 0.05`**: 거리 파라미터다. 소스와 수신점 거리의 곱 항을 상수로 단순화한다.
- **`f`**: 대역 중심 주파수다. `(저역 컷오프 + 고역 컷오프) / 2`이며, 3대역이면 400 / 4400 / 15000 Hz다.
- **`λ = c/f`, `k = 2π/λ`**: 파장과 파수다. 주파수가 높을수록 `k`가 커진다.

```cpp title:deviation.cpp
// deviation.cpp (구조만 발췌, 줄 단위)
const auto n = 2.0f;                         // 칼날 모서리
const auto alpha_i = 0.0f;
const auto alpha_d = alpha_i + Math::kPi + angle;   // ← 입력: 총 꺾인 각
const auto L = 0.05f;

const auto c = PropagationMedium::kSpeedOfSound;
const auto f = (Bands::kLowCutoffFrequencies[band] + Bands::kHighCutoffFrequencies[band]) / 2.0f;  // 대역 중심
const auto l = c / f;                        // 파장
const auto k = (2.0f * Math::kPi) / l;       // 파수

auto D0 = e / (2.0f * n * sqrtf(2.0f * Math::kPi * k));          // 공통 계수 (e = e^{-iπ/4})

// beta1..4 : 입사/회절 각의 합·차 (UTD의 네 항). t_i = cot((π ± β_i)/(2n)).
// N±, a(...) : 모서리 쪽 경계 보정 정수/계수.  F(x) : Fresnel 전이 함수 (x = k·L·a_i).
// D_i = t_i * F(x_i)       (t 가 발산하면, 즉 shadow boundary 근처면 극한식으로 대체 — isFinite 검사)
return abs(D0 * (D1 + D2 + D3 + D4));        // 복소 회절 계수의 크기 = 진폭 이득
```

> [!note] 이 글의 범위
> 이 글은 "어떤 입력이 어떤 출력을 만드는가"에 집중한다. 입력은 `angle`(rad)와 대역 번호이고, 출력은 진폭 이득 `|D|`다. 항별 유도(N±, a, F의 의미)는 [원 논문](http://www-sop.inria.fr/reves/Nicolas.Tsingos/publis/sig2001.pdf)을 참고한다. 코드에서 `L`, `n`, `α_i`가 고정이므로 실질적 자유도는 `angle`과 `band` 두 개뿐이다.

## 9.3 코드 사용 방식

`calcEQForPaths`는 절대값 `D`를 쓰지 않고 **`D(angle) / D(≈0)`**을 쓴다. 즉 "직선일 때 대비 상대 감쇠"다. 그래서 직선(각도 0)이면 모든 대역이 1이고, 꺾일수록 대역별로 줄어든다.

커스텀 모델을 쓰고 싶으면 `DeviationModel(callback, userData)`로 교체할 수 있다. `itest_pathing.cpp`의 `CustomPathingCallback`이 예시다.

---

# 10. 하네스 환경과 디버깅

## 10.1 무엇을 만들었나

**`core/src/test/ProbePath.test.cpp`**
- 손으로 계산 가능한 probe 6개와 벽 1개 장면이다.
- 6개 테스트 케이스(`[ProbePath]`), 단언 45개로 구성된다.

**`core/src/test/CMakeLists.txt`**
- 위 테스트를 `phonon_test`에 등록한다.

**`core/batch/probe_harness_build.bat`**
- 빌드와 `[ProbePath]` 실행을 한 번에 한다.

**`core/_out_dbg/`**
- 브레이크포인트용 별도 빌드 폴더다. `.gitignore`에 추가했다.

테스트가 검증하는 항목은 다음과 같다.

- **가시성 그래프**: 어떤 쌍이 이어지고 어떤 쌍이 막히는지. Q0–Q3, Q2–Q5 포함.
- **최단 경로**: Q0→Q5 길이 10, 편차 π. 순서를 뒤집어도 동일.
- **한 번 꺾임**: Q0→Q4 길이 7, 편차 π/2.
- **벽 끝을 스치는 쌍**: Q0→Q3은 직접 경로, 길이 √41.
- **직접 경로**: 같은 기둥 Q0→Q1, 편차 0.
- **findPaths 통합**: 편차 π, 거리비 0.404, 방향 +z, EQ 3대역, SH DC 0.0282.

## 10.2 별도 빌드 폴더가 필요한 이유

기존 `core/_out`의 **Debug** 구성은 링크가 안 된다. 미리 빌드된 `embree.lib`와 `mysofa.lib`가 **Release 정적 CRT(`/MT`)**인데, Debug는 `/MTd`라서 `_ITERATOR_DEBUG_LEVEL`과 `RuntimeLibrary` 불일치(`LNK2038`)가 난다.

그래서 다음과 같이 우회한다.

1. Embree, IPP, GPU를 끈 `--minimal` 구성으로 별도 트리를 만든다. ray tracing은 기본 BVH를 쓴다.
2. Debug 대신 최적화를 끈 `RelWithDebInfo`를 쓴다. `/MT`라서 의존 라이브러리와 CRT가 맞고, `/Od /Ob0`이라 변수와 브레이크포인트가 정상 동작한다.
3. `mysofa.lib`가 참조하는 `__stdio_common_vsscanf`가 정적 CRT에서 끌려오지 않아 남는 심볼이 있다. 그래서 링커에 `-INCLUDE:__stdio_common_vsscanf`를 준다.

재현 명령은 `core/` 디렉터리에서 실행한다.

```bash title:probe_harness.sh
# 1) 한 번만 설정 (embree 없는 최소 구성)
mkdir -p _out_dbg && cd _out_dbg
python ../build/build.py -p windows -t vs2022 -a x64 -o generate --minimal
cd windows-vs2022-x64

# 2) 디버깅용 플래그 (Git Bash 에서는 "/Od" 가 경로로 변환되므로 대시 형태 사용)
cmake . "-DCMAKE_CXX_FLAGS_RELWITHDEBINFO=-Od -Ob0 -Zi" "-DCMAKE_C_FLAGS_RELWITHDEBINFO=-Od -Ob0 -Zi" \
        "-DCMAKE_EXE_LINKER_FLAGS=-INCLUDE:__stdio_common_vsscanf"

# 3) 빌드 + 실행
cmake --build . --config RelWithDebInfo --target phonon_test --parallel 8
./src/test/RelWithDebInfo/phonon_test.exe "[ProbePath]"
```

설정을 마친 뒤에는 `core/batch/probe_harness_build.bat` 한 번으로 빌드와 실행이 끝난다.

## 10.3 Visual Studio에서 브레이크포인트 걸기

1. `core/_out_dbg/windows-vs2022-x64/Phonon.sln`을 연다.
2. 상단 구성을 **RelWithDebInfo / x64**로 고른다.
3. `phonon_test`를 시작 프로젝트로 설정한다.
4. 프로젝트 속성 → 디버깅 → **명령 인수**에 `[ProbePath]`를 넣는다. 특정 케이스만 보려면 `"Probe harness: runtime*"`처럼 쓴다.
5. 아래 지점에 브레이크포인트를 걸고 F5를 누른다.

> [!note] 테스트마다 새로 bake한다
> `PathingHarness h;`가 테스트마다 새로 bake한다. 한 케이스만 돌리면 해당 bake만 따라갈 수 있다.

## 10.4 중단점 순서와 기대값

1. **`path_visibility.cpp:57`** (`areProbesVisible` 진입): `numSamples=1`이므로 `mSamples.size(0)==0`이고 `else`(점-대-점) 분기로 간다.
2. **`path_visibility.cpp:89`** (`isOccluded` 반환): (from=5, to=0)은 막힘, (3, 0)은 안 막힘. 벽 끝을 스친다.
3. **`path_visibility.cpp:165`** (`push_back`): 완료 후 간선은 12개다. 대칭 완성 후에는 24 엔트리다.
4. **`path_finder.cpp:43`** `findAllShortestPaths` (start=5): `parents = {Q0←Q1, Q1←Q4, Q2←Q5, Q3←Q5, Q4←Q5}`, `cost[Q0]=10`.
5. **`path_data.cpp:56`** (`deviationInternal` 루프): `nodes=[Q4,Q1]`, `distanceInternal=4`, `deviationInternal=0`.
6. **`path_data.cpp:439`** (`lookupShortestPath`): `start=0, end=5`이면 교환 분기다. `firstProbe=Q1`, `lastProbe=Q4`.
7. **`path_simulator.cpp:160`** (`findPaths` 첫 분기): `scene.isOccluded`가 `true`여야 probe 경로 분기로 들어간다.
8. **`probe_manager.cpp:51`** `checkOcclusion`: 이웃 probe가 1개이고 막히지 않는다.
9. **`probe_manager.cpp:119`** `calcWeights`: `weights[] = [1.0]`.
10. **`path_simulator.cpp:367`** `calcAmbisonicsCoeffsForPaths`: `virtualSource = (2, 1.5, 8)`, `distance = 10`.
11. **`path_simulator.cpp:439`** `calcEQForPaths`: `dev = π`, 정규화 후 `[1, 0.375, 0.205]`.
12. **`path_simulator.cpp:487`**: `*totalDeviation = 3.14159`.

감시식(Watch) 예시는 `probes.mProbes[5].influence.center`, `mAdjacent[1]`, `paths[0].firstProbe`, `eqGains[0]@3`이다.

## 10.5 손계산과 코드 대조

- **Q0→Q5 거리**: 손계산 3+4+3 = 10. 코드 결과 `distance == 10`, 일치.
- **Q0→Q5 편차**: 손계산 90°+90° = π. 코드 결과 `3.14159`, 일치.
- **Q0→Q4 거리와 편차**: 손계산 7과 π/2. 코드에서도 일치.
- **Q0–Q3**: 손계산은 벽 끝 위(z=0.5)를 지나는 직접 경로다. 코드 결과 `direct=true`, √41, 일치.
- **거리비**: 손계산 4.00125 / 9.9. 코드 결과 `0.40417`, 일치.
- **SH DC**: 손계산 (1/10)×0.28209. 코드 결과 `0.02821`, 일치.
- **방향**: 손계산 +z. 코드 결과 `0.99995`, 일치.

---

# 11. 실험 아이디어

하네스의 숫자를 바꿔 가며 "예측, 실행, 비교"를 해 보자. 모두 `ProbePath.test.cpp`의 `probePosition()`과 벽 상수만 바꾸면 된다. 각 실험 전에 총 거리, 꺾임 각, 가중치를 손으로 먼저 계산하고, 단언(`CHECK`)을 바꿔 실제와 비교하면 이해가 가장 빨리 굳는다.

> [!example] 벽을 길게 늘리기
> 벽을 z∈[-4, +2]로 늘려 벽 끝을 z=2로 옮긴다.
> - **예측**: Q1–Q4가 막힌다. 새 최단 경로는 더 위로 돌아 Q2–Q3을 경유한다. 길이는 늘고 편차는 같다.
> - **확인할 곳**: 그래프 간선, `nodes`.

> [!example] 벽을 짧게 줄이기
> 벽 끝을 z=-0.5로 줄인다.
> - **예측**: Q0–Q4와 Q1–Q5가 풀린다. 경로가 짧아지고 꺾임이 줄어든다.
> - **확인할 곳**: 편차 감소, EQ 증가.

> [!example] probe 하나 제거
> Q4를 제거한다.
> - **예측**: Q1→Q5는 Q3을 경유한다. 길이와 편차가 바뀐다.
> - **확인할 곳**: 경로 재계산.

> [!example] 구 샘플링 켜기
> `numSamples`를 8, `radius`를 0.3으로 설정한다.
> - **예측**: 벽 끝을 스치는 Q0–Q3의 가시성이 비율 판정으로 바뀐다.
> - **확인할 곳**: `threshold` 민감도.

> [!example] 거리 컷과 경로 길이 제한
> `visRange`를 3으로 줄이거나 `pathRange`를 8로 줄인다.
> - **예측**: `visRange=3`이면 먼 간선이 잘려 그래프가 끊기고 `valid=false`가 된다. `pathRange=8`이면 Q0→Q5(길이 10)가 저장되지 않는다.
> - **확인할 곳**: `areProbesTooFar`, `isValid()`.

> [!example] 이웃 probe 늘리기
> source와 listener를 probe 중심에서 더 어긋나게 둔다.
> - **예측**: 가중치가 여러 probe로 나뉜다. 이웃이 2개 이상이 된다.
> - **확인할 곳**: `calcWeights`.

> [!example] 동적 장애물과 대체 경로
> `findAlternatePaths=true`로 두고 동적 장애물을 추가한다.
> - **예측**: baked 경로가 막히고 A*가 대체 경로를 찾는다.
> - **확인할 곳**: `isPathOccluded`, `findShortestPath`.

---

# 12. 코드 읽기 지도와 주의점

## 12.1 읽는 순서

1. `probe.h`, `probe_batch.h`: 자료구조
2. `probe_generator.cpp`: ① probe 배치
3. `path_visibility.cpp`: ② 가시성
4. `path_finder.cpp` (`findAllShortestPaths`): ③ Dijkstra
5. `path_data.cpp` (`SoundPath`, `BakedPathData`): ④ 압축과 조회
6. `probe_manager.cpp`, `probe_tree.cpp`: 이웃 probe
7. `path_simulator.cpp`: 실시간
8. `deviation.cpp`, `eq_effect.cpp`, `sh.cpp`: 소리 파라미터
9. `path_effect.cpp`: 오디오 처리

## 12.2 알아 두면 좋은 코드의 성질

**저장은 `j<i`만 한다**
- `lookupShortestPath`가 순서를 뒤집어 읽고 first와 last를 교환한다. (6.5)

**`nodes`는 중간 probe만 담는다**
- 양 끝은 포함하지 않는다. 1개이면 한 점에서 한 번 꺾인다는 뜻이다.

**끝 각도는 실시간에 더한다**
- `deviationInternal`은 내부 꺾임만 담는다. 양 끝 각은 `deviation(start, end)`이 더한다.

**각도 기준점은 probe 중심이다**
- `deviation()`은 실제 source/listener가 아니라 probe 중심을 쓴다. probe 간격만큼 근사 오차가 생긴다.

**SH 거리와 거리비는 기준이 다르다**
- SH는 probe→probe 거리(10)를, 거리비는 source 기준(9.9)을 쓴다. 의도된 근사다.

**한도**
- 이웃 probe는 최대 8개(`kMaxProbesPerBatch = 8`)다.
- 경로는 최대 64개(`kMaxPaths = 64`)다.

**직선이 뚫리면 EQ는 1이다**
- 회절 EQ는 직선이 막힌 경우에만 생긴다.

**영벡터 방향 주의**
- probe 중심과 정확히 같은 점에서는 occlusion ray 방향이 NaN이 된다.

**비용**
- bake 비용은 대략 O(n²) ray와 n번의 Dijkstra다.
- 저장은 O(n²) 참조표와 k개 고유 경로다.

## 12.3 한 장 요약

```text
bake:    probe 배치 ─► 보이는 쌍 간선(비용=거리) ─► probe마다 Dijkstra ─► 경로 압축 저장
                                                     (j<i만)            SoundPath + n×n 참조표

runtime: 직선 막힘? ─ 아니오 → 직접 경로 (EQ=1)
                    └ 예 → source = 가장 가까운 probe 1개
                              listener = 영향 probe 최대 8개 (가중치)
                              → 표 조회 → (검증, 대체 경로)
                              → 경로별 { 가상 음원 방향과 거리, 꺾인 각 → UTD EQ }
                              → 가중 합산 → SH 계수 + 대역별 EQ → PathEffect (HRTF)

소리:    "문(마지막 구간) 방향에서", "돌아온 거리만큼 작게", "많이 꺾일수록 고음이 더 먹먹하게"
```

---

# 13. 정리

핵심은 bake에서 경로 표를 미리 만들고, 실시간에는 표 조회와 합성만 하는 것이다.

| 단계 | 하는 일 | 핵심 결과 |
|---|---|---|
| Bake | probe 배치, 가시성 그래프, Dijkstra, 압축 | SoundPath + n×n 참조표 |
| Runtime | 직선 확인, 이웃 probe, 표 조회, 합성 | 방향, 거리, 대역별 EQ |
| 회절 | 꺾인 각을 UTD에 넣는다 | 고음이 가장 많이 깎인다 |

## 참고

- [[core_06_pathing_overview|Pathing 개요]]
- [[core_probe_batch|ProbeBatch]]
- [[core_probe_generator|ProbeGenerator]]
- [[core_probe_manager|ProbeManager]]
- [[core_probe_tree|ProbeTree]]

## 출처

- 코드: `core/src/core/{probe_generator, path_visibility, path_finder, path_data, probe_manager, probe_tree, path_simulator, deviation, eq_effect, sh, path_effect}.cpp`
- 하네스: `core/src/test/ProbePath.test.cpp` (모든 숫자 예제는 이 테스트를 실행해 확인했다)
- UTD 원 논문: Tsingos et al., *Modeling Acoustics in Virtual Environments Using the Uniform Theory of Diffraction*, SIGGRAPH 2001
