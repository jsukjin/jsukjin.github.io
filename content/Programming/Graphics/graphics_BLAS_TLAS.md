---
title: "[Graphics] BLAS와 TLAS 완벽 가이드"
author: KurtJang
tags:
  - Blog
  - "#Programming"
  - "#Graphics"
  - "#CPP"
date: 2026-12-02
draft: "True"
description: 레이 트레이싱의 2단계 가속 구조 BLAS(Bottom-Level)와 TLAS(Top-Level)의 개념, 원리, 구현 이유를 초보자 눈높이로 정리
---

# 1. Introduction

<strong style="color:#b3f594">BLAS</strong>
-  물체 **하나**의 삼각형들을 그 물체 **로컬 좌표** 안에서 묶은 BVH. 
-  물체가 움직여도 바뀌지 않는다.

<strong style="color:#b3f594">TLAS</strong>
-  월드에 놓인 **인스턴스(BLAS + 위치·회전·크기) 전체**를 묶은 BVH. 
- 물체가 움직이면 이쪽만 갱신한다.
- 둘을 **두 층(two-level)**으로 나누면 **같은 모델을 수천 번 배치해도 삼각형 데이터는 한 번만** 저장하고, 움직이는 물체 때문에 전체 트리를 다시 만들 필요가 없다.

> [!info] 선수 지식
> BVH가 무엇인지(상자를 계층으로 묶어 ray 검사량을 줄이는 기법)는 [[graphics_BVH|BVH, Octree 분석]]에서 먼저 보고 오면 이해가 쉽다. 이 글은 BVH 한 개를 **두 개로 나누는 방법**을 다룬다.

---
## 1.1 Case 1 : 장면은 크고 같은 물체는 많다


게임이나 오디오 시뮬레이션에서는 다음과 같은 장면이 흔하다.

- 바위 1,000개가 깔린 산
- 나무 500그루가 있는 숲
- 같은 의자가 수백 개 놓인 방

바위 하나가 삼각형 10,000개로 되어 있다고 하자. 

가장 단순한 방법
- **바위 1,000개의 삼각형을 전부 월드 좌표로 바꿔서 한 개의 큰 BVH로 구성****하는 것이다


![같은 바위 1,000개를 복사하는 방식과 공유하는 방식 비교](blas_tlas_01_instancing.svg|760)

| 항목 | 복사 방식 (Naive) | 인스턴싱 방식 (BLAS + TLAS) |
|---|---|---|
| 삼각형 저장 | 10,000 × 1,000 = **10,000,000개** | 10,000개 (한 번) |
| 위치 정보 | 삼각형마다 월드 좌표 | 인스턴스마다 변환 행렬 1개 |
| 바위 한 개만 움직이면 | 그 바위 삼각형 1만 개를 전부 다시 씀 | 변환 행렬만 바꾸면 끝 |
| 빌드 비용 | 1,000배 큰 BVH 한 번 | 작은 BVH 한 번 + 가벼운 TLAS |

핵심은 **"모양(geometry)"과 "배치(placement)"를 분리하는 것**이다. 
모양은 한 번만 저장하고, 배치는 "이 모양을 여기에 이 방향으로 놓아라"라는 
작은 정보로만 기록한다. 
이것을 <strong style="color:#ffb15b">인스턴싱(instancing)</strong>**이라고 부른다.

> [!tip] 비유
> 학교 시험지를 생각해 보자. 1,000명에게 시험지를 나눠 줄 때 문제지 내용을 1,000장 인쇄하는 대신, **문제지 원본 1장을 두고 각 책상에는 "이 문제지를 쓰라"는 쪽지만 주는 것**과 같다. 원본(BLAS)은 하나, 쪽지(인스턴스)는 여러 개다.

---

# 2. Stracture

![BLAS와 TLAS의 계층 관계](blas_tlas_02_two_level.svg|700)

위 그림을 아래에서 위로 읽으면 한 층씩 이해하기 쉽다.

1. **면(삼각형)** : 실제로 빛·소리가 부딪히는 가장 작은 단위
2. **BLAS** : 삼각형들을 묶은 **객체 로컬 BVH**. 객체 하나당 하나
3. **인스턴스** : "BLAS 하나를 어디에 어떻게 놓을지" 적은 레코드
4. **TLAS** : 인스턴스들을 묶은 **월드 BVH**. 장면 전체에 하나

> [!info] Ray 진행 순서
> 위에서 아래로 읽으면 **ray 질의가 내려가는 순서**다. 
먼저 TLAS에서 "이 ray가 대충 어느 인스턴스 근처를 지나가나?"를 찾고, 
맞은 인스턴스의 BLAS로 내려가서 "정확히 어느 삼각형과 만나나?"를 찾는다.

---

# 3. BLAS (Bottom-Level Acceleration Structure)

## 3.1 정의

BLAS는 <strong style="color:#ffb15b">하나의 모양(geometry)"에 대한 BVH다</strong>
중요한 조건은 이 트리가 <strong style="color:#b3f594">객체의 로컬 좌표계</strong>이다
<font color="#ffb15b">즉 모델의 원점과 축을 기준으로 삼각형의 좌표를 저장하고<br> 월드에서 어디에 있는지는 전혀 모른다</font>

![로컬 좌표의 형상을 4개 잎으로 나눈 BLAS 트리](blas_tlas_03_blas.svg|760)

## 3.2 왜 로컬 좌표인가?

- 같은 모델이 1,000개 있어도 **BLAS는 1개**면 충분하다.
- 객체가 이동·회전·확대되어도 **삼각형 좌표는 그대로**다. 바뀐 것은 TLAS 쪽 변환뿐이다.
- 따라서 BLAS는 **무겁지만 한 번 만들면 오래 쓸 수 있는** 구조가 된다.

## 3.3 BLAS 안에서 일어나는 일

1. 루트 AABB에 ray가 부딪히는지 검사
2. 부딪혔다면 자식 노드 두 개를 검사 (빗나간 가지는 통째로 건너뜀)
3. 잎에 도달하면 그 안의 삼각형과 정확히 교차 검사
4. 가장 가까운 교차점의 거리 `t`를 기록

> [!info] 주의
> BLAS 안에서 ray는 **로컬 좌표로 바뀐 상태**다. 그래서 BLAS를 순회하는 동안에는 변환 계산이 필요 없다. 변환은 TLAS에서 BLAS로 **들어가는 순간 한 번** 일어난다.

---

# 4. TLAS (Top-Level Acceleration Structure)

## 4.1 정의

**TLAS**는 <strong style="color:#b3f594">"인스턴스들의 BVH"</strong>다. 
잎 노드 하나가 **인스턴스 하나**에 해당하고, 각 잎은 다음 정보를 가진다.

| 필드 | 설명 |
|---|---|
| BLAS 참조 | 어떤 모양인지 가리키는 포인터/인덱스 |
| Transform | 로컬 → 월드 변환 행렬 (위치·회전·크기) |
| 월드 AABB | 변환을 적용한 뒤의 상자. TLAS 트리를 만들 때 쓴다 |
| Instance ID | 어떤 객체인지 식별하는 값 (충돌 결과에서 사용) |

![TLAS 트리 안에서 인스턴스의 월드 AABB가 묶이는 모습](blas_tlas_04_tlas.svg|760)

## 4.2 TLAS의 내부 노드

내부 노드는 자식 인스턴스들의 <strong style="color:#b3f594">"월드 AABB를 전부 감싸는 큰 상자"</strong>다. 
그래서 <font color="#ffb15b">"이 가지 아래에는 ray와 닿을 수 있는 인스턴스가 하나도 없다"</font>를 
한 번에 판단할 수 있다.

## 4.3 왜 AABB를 월드 좌표로 쓰는가?

TLAS는 **가볍게 걸러내는 역할**만 하면 된다. 정확한 삼각형 검사는 BLAS가 한다. 
그래서 TLAS 단계에서는 <strong style="color:#ffb15b">정밀도보다 빠른 판단이 중요</strong>하고, 월드 좌표의 AABB면 충분하다.

> [!warning] 회전 주의
> 회전된 객체의 AABB는 **로컬 AABB의 8개 꼭짓점을 변환한 뒤 축별 최소·최대를<br> 취해서** 구해야 한다. 
> 로컬 상자를 그대로 쓰면 회전된 객체의 일부가 TLAS 상자 밖으로 빠져나가 교차를 놓친다. 
> 위 그림의 인스턴스 B처럼 회전한 상자는 원래 상자보다 **더 큰 월드 AABB**를 갖는다.

---

# 5. ray 하나가 지나가는 과정

![레이가 TLAS, BLAS, 삼각형을 거쳐 적중점을 찾는 순서](blas_tlas_05_ray_path.svg|760)

위 흐름을 실제 질의 의사코드로 옮기면 다음과 같다.

```cpp
// 의사코드: 월드 ray로 가장 가까운 교차를 찾는다
Hit TraceRay(const Ray& worldRay, const TLAS& tlas)
{
    Hit best = Miss();
    float tMax = worldRay.tMax;

    // 1. TLAS 순회: 인스턴스 월드 AABB와 먼저 비교
    for (Instance* inst : tlas.CandidateInstances(worldRay, tMax))
    {
        // 2. 역변환: 월드 ray를 인스턴스의 로컬 좌표로 옮긴다
        Ray localRay = inst->transform.Inverse().Apply(worldRay);
        localRay.tMax = tMax;

        // 3. BLAS 순회: 로컬 BVH 안에서 삼각형 교차 검사
        Hit h = inst->blas->Intersect(localRay);

        // 4. 더 가까운 교차가 나오면 갱신하고, 탐색 범위를 줄인다
        if (h.valid && h.t < tMax)
        {
            best = h;
            best.instanceID = inst->id;
            tMax = h.t;   // 이후 인스턴스는 이 거리보다 가까운 것만 본다
        }
    }
    return best;
}
```

> [!tip] 핵심 포인트
> `tMax`를 줄여 나가는 것이 중요하다. 
> 먼저 찾은 교차보다 멀리 있는 인스턴스는 BLAS까지 내려갈 필요가 없다. 
> 이 때문에 **가까운 것부터 찾으면 더 빨라진다**.

## 5.1 Node를 방문하는 순서: 스택 순회

예제의 `Tlas::intersect`와 `TriangleBvh::intersect` 안에 있는 
`while (sp > 0)` 루프가 실제 탐색이다. 
재귀 대신 **명시적 스택**을 쓰는 이유는 두 가지다. 
깊이를 미리 알 수 있고, GPU·SIMD 구현에서도 같은 구조를 그대로 옮길 수 있다.

![스택으로 BVH를 내려가며 빗나간 가지를 건너뛰는 순서](blas_tlas_09_traversal.svg|760)

한 노드를 꺼냈을 때 하는 일은 항상 같다.

1. **slab 테스트**: 각 축에 대해 ray가 상자의 면과 만나는 `t_near`, `t_far`를 구한다. `t_enter = max(t_near)`, `t_exit = min(t_far)`를 계산한다.
2. **판정**: `t_enter ≤ t_exit`이고 구간 `[0, tMax]`와 겹치면 통과. 아니면 이 노드 아래 전체를 버린다.
3. **통과한 노드**: 잎이면 삼각형(또는 인스턴스)을 검사하고 `tMax`를 갱신한다. 
   내부 노드면 자식 두 개를 스택에 넣는다.
4. 스택이 빌 때까지 반복한다.

> [!info] 자식을 넣는 순서도 성능에 영향을 준다
> 가까운 자식을 **나중에** 넣으면 먼저 꺼내져서 더 일찍 교차를 찾고 `tMax`가 빨리 줄어든다. 줄어든 `tMax` 덕분에 뒤따르는 가지가 더 많이 버려진다. 이를 front-to-back 순서라고 부른다.

## 5.2 closest-hit과 any-hit은 목적이 다르다

| 질의          | 질문                               | 동작                       | 비용  |
| ----------- | -------------------------------- | ------------------------ | --- |
| closest-hit | 가장 가까운 표면은 어디인가? (반사 위치, 법선이 필요) | 모든 후보를 보고 `tMax`를 계속 줄인다 | 높음  |
| any-hit     | 중간에 뭔가 있는가? (차폐, 그림자 여부)         | 하나라도 맞으면 즉시 종료           | 낮음  |


> [!info] TIPS
> 음향 시뮬레이션에서 "소스와 청자 사이가 막혔는가"는 대부분 any-hit으로 충분하다. 
> 반사 경로를 만들 때만 closest-hit이 필요하다.


---

# 6. 변환(Transform)을 다룰 때 가장 많이 틀리는 부분

ray를 로컬 좌표로 옮길 때는 **원점과 방향을 각각 역변환**한다.

![월드 좌표와 로컬 좌표에서 같은 t를 쓰는 방식](blas_tlas_06_transform_ray.svg|760)

- 원점: `O_l = M⁻¹ · O_w`
- 방향: `D_l = M⁻¹ · D_w`
- 적중 위치: `P(t) = O + t · D` 에서 **같은 t**를 그대로 쓴다

## 6.1 방향 벡터를 정규화하면 안 되는 이유

`D_l`을 단위 벡터로 다시 만들고 싶은 유혹이 있다. 하지만 그러면 `t`의 단위가 바뀐다.

- 월드에서 `t = 10`은 "10 m 앞"이라는 뜻이다.
- 스케일이 2배인 객체에서 `D_l`을 정규화하면 로컬 `t = 10`은 월드에서 
  `20 m` 앞이 되어 버린다.
- 그 결과 **다른 인스턴스와 거리를 비교할 때 순서가 뒤집힌다.**

따라서 `D_l`은 **정규화하지 않고** 그대로 쓰고, 최종 적중 거리는 **월드 `t`**로 비교한다.

## 6.2 법선(normal)은 다르게 다룬다

법선은 위치와 달리 <strong style="color:#b3f594">역전치(inverse transpose) </strong>행렬로 변환해야 비뚤어지지 않는다. 
비균일 스케일(x만 2배 등)이 들어가면 특히 중요하다. 
처음 구현할 때는 법선 방향이 이상하게 나오는 버그가 흔하다.

---

# 7. 인스턴스를 움직일 때: 무엇을 다시 계산하나?

장면이 바뀌는 방식에 따라 비용이 완전히 달라진다.

![장면 변화 유형별로 BLAS와 TLAS 중 무엇을 다시 계산하는지](blas_tlas_07_update.svg|760)

| 변화 | BLAS | TLAS | 비용 |
|---|---|---|---|
| 아무것도 안 움직임 | 재사용 | 재사용 | 0 |
| 객체 이동·회전 | 재사용 (형상 불변) | 해당 잎의 AABB 갱신 후 **refit** | 낮음 |
| 새 객체 추가·삭제 | 새 모델이면 빌드, 아니면 재사용 | **rebuild** | 높음 |

## 7.1 refit과 rebuild

<strong style="color:#b3f594">refit </strong>
- 트리 구조는 그대로 두고 잎부터 루트까지 AABB 값만 다시 계산한다. 
  빠르지만 구조가 나빠지면 질의가 느려진다.

<strong style="color:#b3f594">rebuild </strong>
-  트리 구조를 처음부터 다시 짠다. 느리지만 품질이 좋다.


움직이는 물체가 적으면 refit으로 충분하고, 많이 바뀌면 rebuild가 낫다. 
그 경계는 실제로 측정해서 정해야 한다.

> [!info] 중요한 설계 결정
> 움직이는 물체는 TLAS에만 영향을 주고 BLAS는 그대로다. 
> 그래서 **"움직이는 물체가 많은 장면"에서도 무거운 BLAS 빌드를 반복하지 않는다.** 
> 이것이 두 단계 구조를 쓰는 가장 큰 이유 중 하나다.

---

# 8. 왜 구현해야 하는가?

## 8.1 이유 1: 메모리를 줄이기 위해

앞의 바위 예제처럼 같은 모델을 많이 배치하면 **삼각형 데이터가 배치 수만큼 늘어나지 않는다.** 장면이 커질수록 차이가 극적으로 벌어진다.

## 8.2 이유 2: 움직이는 물체를 싸게 처리하기 위해

차량, 캐릭터, 문처럼 움직이는 물체가 있는 장면에서 매 프레임 전체 BVH를 다시 만들면
CPU/GPU 시간이 금방 바닥난다. 두 단계로 나누면 **움직이는 것은 TLAS만 갱신**하면 된다.

## 8.3 이유 3: 빌드 시점을 분리하기 위해

![빌드와 질의를 단계별로 나눈 흐름](blas_tlas_08_pipeline.svg|760)

- **BLAS**는 무겁지만 모델이 로드될 때 **한 번** 만든다.
- **TLAS**는 가볍지만 매 프레임 **갱신**한다.

이렇게 나누면 "무거운 작업은 미리, 가벼운 작업은 매번"이라는 원칙을 자연스럽게 지킬 수 있다.

## 8.4 이유 4: 하드웨어 가속을 그대로 쓰기 위해

현대 GPU의 레이 트레이싱 API(DirectX Raytracing, Vulkan `VK_KHR_acceleration_structure`)도
 이 구조를 **표준으로 정의**하고 있다. 
 즉 BLAS/TLAS를 이해하지 못하면 API 문서의 빌드 호출과 인스턴스 설정을 제대로 쓸 수 없다.

> [!example] 실제 API에서 보이는 모습 (개념 예시)
> ```cpp
> // 1. 모델마다 BLAS를 한 번 만든다
> BuildBLAS(meshVertices, meshIndices, &blas);
>
> // 2. 배치마다 인스턴스를 기록한다
> InstanceDesc inst;
> inst.transform   = worldMatrix;      // 3x4 행렬
> inst.blasAddress = blas.address;     // 같은 BLAS를 여러 번 가리킴
> inst.instanceID  = objectId;
> instances.push_back(inst);
>
> // 3. 인스턴스 목록으로 TLAS를 만들거나 갱신한다
> BuildTLAS(instances, mode /* build or refit */, &tlas);
> ```


---

# 9. 간단한 구현 예제 

앞의 설명을 그대로 옮긴 최소 구현이다. 

| 이름            | 역할                                   | 실제 시스템에서 대응                                 |
| ------------- | ------------------------------------ | ------------------------------------------- |
| `TriangleBvh` | 삼각형 BVH (median split, 잎당 삼각형 2개 이하) | BLAS (로컬 좌표) — 같은 클래스를 월드 좌표에 쓰면 global BVH |
| `Instance`    | BLAS 포인터 + 변환 `M, t` + 월드 AABB       | 인스턴스 레코드                                    |
| `Tlas`        | 인스턴스들의 BVH                           | TLAS                                        |
| `bruteForce`  | 선형 탐색 (검증용 정답)                       | —                                           |

핵심 부분만 발췌하면 다음과 같다.

```cpp
// 인스턴스의 월드 AABB: 로컬 상자 8개 꼭짓점을 변환한 뒤 감싼다
Instance makeInstance(const TriangleBvh* blas, Mat3 m, Vec3 t, int id) {
    Instance in{blas, m, inverse(m), t, AABB{}, id};
    const AABB& lb = blas->bounds();
    for (int i = 0; i < 8; ++i) {
        Vec3 c{(i & 1) ? lb.hi.x : lb.lo.x,
               (i & 2) ? lb.hi.y : lb.lo.y,
               (i & 4) ? lb.hi.z : lb.lo.z};
        in.worldBox.grow(m.mul(c) + t);
    }
    return in;
}

// TLAS 잎에서 인스턴스를 검사하는 부분 (Tlas::intersect 발췌)
const Instance& in = inst_[i];
// 1) 월드 ray -> 로컬 ray: 점은 (p - t)에 역행렬, 방향은 역행렬만 곱한다 (정규화 안 함)
Ray local{in.mInv.mul(ray.o - in.t), in.mInv.mul(ray.d), cur.tMax};
// 2) 공유 BLAS에서 로컬 최근접 교차
Hit h = in.blas->intersect(local);
if (h.valid() && h.t < cur.tMax) {
    best = h;
    best.instance = in.id;
    best.n = normalize(in.mInv.mulT(h.n));  // 법선: (M^-1)^T * n
    cur.tMax = h.t;
}
```

장면은 타일 하나(삼각형 128개)를 BLAS로 한 번 만들고, 같은 BLAS를 인스턴스 3개로 배치한다. 
같은 ray 20,000개를 TLAS와 선형 탐색으로 비교해 결과가 같은지도 확인한다.

```text
[메모리] BLAS 삼각형 128개 + 인스턴스 3개 / global 삼각형 384개
[노드 수] BLAS 127, TLAS 3, global 511

hit   t=7.000  instance=2  normal=(0.00, 0.00, 1.00)
hit   t=10.000  instance=1  normal=(0.00, 0.00, 1.00)
miss

[검증] 20000 ray 중 적중 3198, TLAS와 선형 탐색 불일치 0
```

> [!note] 빌드 확인 범위
> MSVC(Visual Studio 2022, `/std:c++17 /EHsc /O2 /W4`)로 컴파일하고 실행해서 위 출력을 얻었다. 이 코드는 **구조를 보여 주기 위한 교육용**이다. SAH 빌드, SIMD, 메모리 정렬, 실수 오차 처리(d 성분이 0인 경우 등)는 생략했다.

---

# 10. 장단점 분석

## 10.1 세 가지 구조 비교

질문은 보통 세 가지다. 모든 것을 한 트리에 넣을지(global), 
2단계로 나눌지(TLAS + BLAS), 객체별 BVH를 리스트로 둘지(BLAS만)다.

| 항목          | A. Global BVH <br>(월드 삼각형 전부) | B. TLAS + BLAS <br>(2단계) | C. 객체별 BVH 리스트 (TLAS 없음) |
| ----------- | ----------------------------- | ------------------------ | ------------------------ |
| 삼각형 저장      | 배치 수에 비례 (384개)               | 모델당 1번 (128개)            | 모델당 1번 (128개)            |
| 추가 저장       | 없음                            | 인스턴스 레코드 3개              | 객체마다 AABB + 변환           |
| 메모리 (노드)    | 511                           | 127 + 3 = 130            | 객체 수 × 127               |
| 질의 속도       | **가장 빠름** (한 트리 안에서 최적 분할)    | 빠름 (상위 단계에서 대부분 걸러짐)     | 객체 수가 많으면 선형에 가까움        |
| 움직임 1개      | 전체 재빌드 또는 해당 삼각형 전부 갱신        | TLAS refit만              | 해당 객체 AABB 갱신            |
| 구현 난이도      | 낮음 (변환 불필요)                   | 중간 (역변환, 법선 변환)          | 낮음                       |
| 스트리밍(일부 로드) | 어려움 (한 트리가 한 덩어리)             | 쉬움 (BLAS, 인스턴스 단위로 로드)   | 쉬움                       |
| 적합한 장면      | 정적 맵, 움직임 없음                  | 같은 모델이 많고 일부만 움직임        | 객체 수가 적을 때 (수십 개)        |

## 10.2 Global BVH는 어떻게 하는가

모든 인스턴스의 삼각형을 월드 좌표로 미리 변환해서 하나의 BVH에 넣는다. 
질의는 가장 단순하고 빠르다. 대신 **배치 수에 비례해서 메모리와 빌드 시간이 늘어난다**. 
바위 한 개가 움직이면 그 바위 삼각형 전부를 바꾸고 트리를 다시 맞춰야 한다.

- 장점: 가장 빠른 질의, 변환 계산이 없어 간단함, 정적 장면에서 최고의 품질
- 단점: 중복 저장, 움직이는 물체에 취약, 스트리밍 어려움

## 10.3 TLAS + BLAS 구조의 장점과 단점

**장점**
- 같은 모델을 수천 번 배치해도 삼각형 데이터는 한 번만 저장한다.
- 움직임은 TLAS 갱신으로 해결된다. 모델 수만큼의 무거운 BVH는 그대로 둔다.
- BLAS 단위로 로드·해제할 수 있어 스트리밍과 궁합이 좋다.
- 하드웨어 레이 트레이싱 API가 이 구조를 표준으로 제공한다.

**단점**
- **두 번의 순회와 한 번의 변환** 비용이 추가된다. 
  인스턴스가 많고 각 BLAS가 작으면 상위 단계 오버헤드가 두드러진다.
- 인스턴스 AABB는 회전하면 커진다(4절). 가느다란 물체를 회전해 배치하면 쓸데없는 
  검사가 늘어난다.
- TLAS 품질이 낮아질 수 있다. refit만 반복하면 상자가 점점 겹치고 질의가 느려진다. 
  일정 주기로 rebuild가 필요하다.
- 변형(deform)되는 물체(스키닝 캐릭터 등)는 BLAS 자체를 갱신해야 한다. 
  공유의 이득이 줄어든다.
- 표준 API에서는 보통 **인스턴스 안에 다시 인스턴스를 넣는 중첩을 허용하지 않는다**. 
  2단계에서 멈춘다.

## 10.4 TLAS 자체의 장점과 단점

TLAS는 "상자의 상자"다. 장점과 단점을 따로 보면 다음과 같다.

| 구분     | 내용                                                                                                                                  |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| <br>장점 | 노드 수가 적어 갱신이 싸다 (예제: 인스턴스 3개면 노드 3개). <br>인스턴스 추가·삭제를 rebuild로 쉽게 처리. 하나의 장면에서 정적·동적을 나눠 <br>관리하기 쉽다.                               |
| <br>단점 | TLAS 상자는 **월드 AABB**라서 회전·스케일된 물체에서 과대 추정이 생긴다. <br>인스턴스 수가 많으면 TLAS 깊이가 커지고, 잎 하나가 BLAS 전체를 가리킨다. <br>품질 저하를 rebuild 전까지 측정하기 어렵다. |

## 10.5 장면 특성에 따른 선택 기준

- 정적 맵에 객체가 적고 움직임이 없다 → **Global BVH**
- 같은 모델이 많고 일부만 움직인다 → **TLAS + BLAS**
- 객체가 수십 개이고 대부분 독립적으로 움직인다 → **객체별 BVH 리스트**도 충분하다
- 전부 움직이고 매 프레임 바뀐다 → 질의 비용보다 **빌드·갱신 비용**이 병목이 된다. 
  이때는 13절의 대체 기법을 검토한다.

---

# 11. 다른 방식들 (대체제)

BLAS/TLAS가 항상 정답은 아니다. 아래 방식들은 장면과 목적에 따라 더 나을 수 있다. 먼저 전체 지도를 보고, 계열별로 **좋은 점 → 나쁜 점 → 쓰임** 순서로 읽으면 된다.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#111827","darkMode":true,"primaryColor":"#3d6049","primaryTextColor":"#dfe2e6","primaryBorderColor":"#cbd5e1","secondaryColor":"#334f70","secondaryTextColor":"#dfe2e6","secondaryBorderColor":"#cbd5e1","tertiaryColor":"#665b32","tertiaryTextColor":"#dfe2e6","tertiaryBorderColor":"#cbd5e1","clusterBkg":"#743737","clusterBorder":"#cbd5e1","lineColor":"#cbd5e1","textColor":"#dfe2e6","nodeTextColor":"#dfe2e6","actorBkg":"#303943","actorBorder":"#cbd5e1","actorTextColor":"#dfe2e6","actorLineColor":"#cbd5e1","signalColor":"#cbd5e1","signalTextColor":"#dfe2e6","labelBoxBkgColor":"#743737","labelBoxBorderColor":"#cbd5e1","labelTextColor":"#dfe2e6","activationBkgColor":"#334f70","activationBorderColor":"#cbd5e1","noteBkgColor":"#665b32","noteBorderColor":"#cbd5e1","noteTextColor":"#dfe2e6"}}}%%
flowchart TB
    Root["레이 질의 가속<br/>대체 방식"] --> Grid["공간 분할<br/>격자 · kd-tree · Octree"]
    Root --> BVHF["BVH 계열<br/>Wide BVH · SAH · LBVH"]
    Root --> Audio["음향 특화<br/>포털 · Probe · Image source · Beam"]
    Root --> Heavy["파동 · 하드웨어<br/>FDTD · 하드웨어 RT"]

    classDef level1 fill:#3d6049,stroke:#cbd5e1,color:#dfe2e6,stroke-width:1.5px;
    classDef level2 fill:#334f70,stroke:#cbd5e1,color:#dfe2e6,stroke-width:1.5px;
    classDef level3 fill:#665b32,stroke:#cbd5e1,color:#dfe2e6,stroke-width:1.5px;
    classDef level4 fill:#743737,stroke:#cbd5e1,color:#dfe2e6,stroke-width:1.5px;
    class Root level1;
    class Grid,BVHF level2;
    class Audio level3;
    class Heavy level4;
    linkStyle default stroke:#cbd5e1,stroke-width:1.5px;
```

## 11.1 공간 분할 계열

> [!info] 공간을 칸이나 면으로 나눈다
> 질의는 칸을 따라 이동하며 "지나가는 칸에 무엇이 있나"를 확인한다.

- **균일 격자 + DDA**
  - <strong style="color:#b3f594">좋은 점</strong>: 구현이 가장 간단하고, 칸을 순서대로 건너뛰므로 빠르다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 장면이 고르지 않으면 빈 칸과 빽빽한 칸이 섞여 낭비된다. 큰 물체는 여러 칸에 중복된다
  - <strong style="color:#ffb15b">쓰임</strong>: 중·원거리 voxel 질의 (Harmonis 설계 문서의 DDA)
- **kd-tree**
  - <strong style="color:#b3f594">좋은 점</strong>: 정적 장면에서 질의가 빠르고 공간 분할이 세밀하다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 걸친 객체가 중복되고, 움직이는 물체에 약하다
- **Octree**
  - <strong style="color:#b3f594">좋은 점</strong>: 구조가 단순하고 공간 질의가 쉽다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 불균형 장면에서 깊이와 빈 노드가 낭비된다. 비교는 [[graphics_BVH]] 참고

## 11.2 BVH 계열

> [!tip] 구조는 BVH 그대로, 빌드 방식이나 메모리 배치를 바꾼다

- **Wide BVH (4-wide, 8-wide)**
  - <strong style="color:#b3f594">좋은 점</strong>: SIMD로 자식 상자를 한 번에 검사하고 캐시 효율이 좋다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 구현이 복잡하다
  - <strong style="color:#ffb15b">쓰임</strong>: Embree 등 고성능 트레이서 내부
  
- **SAH · binned SAH 빌더**
  - <strong style="color:#b3f594">좋은 점</strong>: 질의가 가장 빠르다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 빌드가 느리다
  - <strong style="color:#ffb15b">쓰임</strong>: 정적 장면의 오프라인 빌드
  
- **LBVH (Morton 코드)**
  - <strong style="color:#b3f594">좋은 점</strong>: GPU에서 빌드가 매우 빠르다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 품질이 SAH보다 낮다
  - <strong style="color:#ffb15b">쓰임</strong>: 매 프레임 빌드가 필요한 경우

## 11.3 음향 특화 계열

> [!example] 소리는 "벽에 막히는가, 돌아가는가, 반사되는가"를 본다
> 같은 ray 질의라도 실내 구조, 미리 계산한 정보, 거울 반사 같은 방식을 쓰면 
> 계산량이 크게 줄어든다.

- **포털 · 셀 기반 가시성**
  - <strong style="color:#b3f594">좋은 점</strong>: 방과 문(포털) 그래프로 전파 경로를 찾아 실내 음향에 자연스럽고 계산이 적다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 실외나 복잡한 형상에 약하다
  - <strong style="color:#ffb15b">쓰임</strong>: 실내 occlusion, 룸 리버브
  
- **Probe 가시성 그래프**
  - <strong style="color:#b3f594">좋은 점</strong>: 런타임 질의가 거의 조회 수준이다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 베이크가 필요하고 움직임에 약하다
  - <strong style="color:#ffb15b">쓰임</strong>: 경로 탐색, occlusion ([[grapchis_ProbeVisibilityGraph]])
  
- **Image source (가상 음원)**
  - <strong style="color:#b3f594">좋은 점</strong>: 1차 반사가 정확하고 저렴하다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 정적 벽에 한정되고, 반사 차수가 늘면 계산이 급증한다
  - <strong style="color:#ffb15b">쓰임</strong>: Wwise Reflect 플러그인
  
- **Beam · frustum tracing**
  - <strong style="color:#b3f594">좋은 점</strong>: ray 대신 묶음(빔)을 보내 같은 방향의 질의를 한 번에 처리한다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 경계가 복잡한 장면에서 빔이 자주 쪼개진다
  - <strong style="color:#ffb15b">쓰임</strong>: 초기 음향 시뮬레이터

## 11.4 파동 · 하드웨어 계열

> [!warning] 정확도가 높을수록 비용도 크게 올라간다

- **파동 시뮬레이션 (FDTD 등)**
  - <strong style="color:#b3f594">좋은 점</strong>: 회절과 간섭까지 정확하다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 계산량이 매우 크고 베이크 중심이다
  - <strong style="color:#ffb15b">쓰임</strong>: Project Acoustics (14절)
  
- **하드웨어 RT (DXR, Vulkan RT, Metal, OptiX)**
  - <strong style="color:#b3f594">좋은 점</strong>: BLAS/TLAS 같은 가속 구조를 GPU 하드웨어와 드라이버가 관리한다
  - <strong style="color:#ff6b6b">나쁜 점</strong>: 플랫폼에 의존하고, 음향 질의에 그대로 쓰기 어렵다
  - <strong style="color:#ffb15b">쓰임</strong>: 그래픽 렌더링 (이 글의 구조를 표준으로 제공)

> [!tip] 선택 요약
> - 장면이 고르고 격자로 표현 가능 → **격자 / DDA**
> - 정적 장면에서 최고 질의 속도 → **SAH BVH 또는 kd-tree**
> - 같은 모델 반복 + 일부 움직임 → **TLAS + BLAS**
> - 실내 음향 → **포털 그래프 + 제한된 ray**
> - 실시간 반사 1차만 필요 → **image source**

---

# 12. 상용 엔진 예제 

세 시스템 모두 공개 문서에 내부 BVH 구조를 자세히 적지 않는다. 아래 내용은 **공개 자료에서 확인한 것**과 **확인하지 못한 것**을 구분해서 적었다. 확인하지 못한 항목은 추정으로 쓰지 않았다.

## 12.1 Steam Audio (Valve)

Steam Audio는 장면 구현이 공개되어 있어 가장 자세히 볼 수 있다.

- **Scene 타입 4종**:
	- Default(자체 ray tracer), Embree(Intel), Radeon Rays(OpenCL), 
	  Custom(사용자가 교차 함수를 제공). 
	- Custom은 Steam Audio가 가속 구조를 전혀 만들지 않는다. [공식 C API 문서](https://valvesoftware.github.io/steam-audio/doc/capi/scene.html)

- **StaticMesh**
	- 움직이지 않는 지오메트리(건물, 지형) `iplStaticMeshAdd` / `iplStaticMeshRemove`로 
	  붙이고 뗀다.
	
- **InstancedMesh**
	- 서브 씬 하나와 지역→월드 변환을 받는다. 
	  변환은`iplInstancedMeshUpdateTransform`으로 바꾼다.
	- **강체 운동만 지원하고 변형은 안 된다.** 
	- 서브 씬은 여러 번 인스턴싱해도 메모리 부담이 크지 않다고 문서에 적혀 있다.
	
- **Commit**
	- 인스턴스 추가·삭제·변환 후에는 `iplSceneCommit()`을 호출해야 반영된다. 
	- 문서는 프레임당 한 번 호출을 권장한다.
	
- **내부 구현 (로컬 소스 분석)**
	- `InstancedMesh`는 서브 씬을 `shared_ptr`로 잡고, 4×4 변환과 역변환을 캐시하며,
	  변경 여부 플래그를 둔다. 
	- 레이 질의는 **ray를 역행렬로 로컬 공간에 옮겨 교차하고 결과를 다시 월드로 바꾼다**. 
	- 법선은 역전치로 변환한다.  이것은 이 글의 BLAS + 인스턴스 구조와 같다. 
	- 자세한 내용은 로컬 분석 노트 [core_instanced_mesh](../../../Audio/SteamAudio/core/detail/geometry/core_instanced_mesh.md)를 참고한다.
	
- **Embree 경로**
	- 장면을 `RTC_BUILD_QUALITY_HIGH`, `RTC_SCENE_FLAG_DYNAMIC`로 만든다. 
	- 자세한 내용은 [core_acceleration_backends](../../../Audio/SteamAudio/core/detail/backend/core_acceleration_backends.md) 노트를 참고한다.
	
- **버전 이력**
	- 인스턴스 메시는 처음에 Embree에서만 지원되었고, 
	  이후 다른 백엔드에서도 동작하도록 확장되었다. 
	- 릴리스 노트는 [v2.0-beta.17](https://github.com/ValveSoftware/steam-audio/releases/tag/v2.0-beta.17)을 참고한다.
	
- **커뮤니티 보고 (검증 안 됨)**
	- 제3자 프로젝트 이슈에서는 Embree 아래에서 인스턴스가 있으면 커밋마다 
	  최상위 BVH가 전체 재빌드된다고 보고했다. 
	- 항등 변환 인스턴스 배치로 이를 피했다는 내용도 있다. 공식 문서가 아니라 참고용이다.


> [!tip] 요약
> Steam Audio는 "BLAS(서브 씬) + 역변환 인스턴스 + 커밋 기반 TLAS 갱신"이라는 
> 이 글의 구조를 그대로 쓴다. 다만 강체 운동만 허용하고, 갱신은 커밋 단위로 묶는다.

## 12.2 Wwise Spatial Audio (Audiokinetic)

- **반사·회절 엔진**
	- 2019.2부터 확률적 ray tracing(stochastic ray tracing)이 반사와 회절의 전파 경로를 
	  담당한다고 공지되었다. [Wwise 2019.2 발표](https://www.audiokinetic.com/en/community/blog/wwise-2019.2/)
	
- **Geometry API**
	- 삼각형에 흡수·투과 특성을 붙여 제출한다. 반사, 회절, 투과, 삼각형 단위 occlusion을 
	  계산한다. [Part 2 – Diffraction](https://blog.audiokinetic.com/en/a-wwise-approach-to-spatial-audio-part-2-diffraction/)
	
- **Reflect 플러그인**
	- 가상 음원(image source)으로 동적 1차 반사를 만든다. 
	  학술 연구는 다중 탭 지연선과 필터로 이를 구현한다고 설명한다. [Part 3 – Beyond Early Reflections](https://www.audiokinetic.com/en/community/blog/a-wwise-approach-to-spatial-audio-part-3-beyond-early-reflections/)
- **역할 분담**
	- 공간 음향 룸(Room)과 포털은 후반 잔향에 쓰이고, 지오메트리 기반 시뮬레이션은 
	  직접음과 초기 반사에만 쓴다. CPU 비용을 줄이기 위한 설계다.
	
- **엔진 통합**
	- Unreal의 AkGeometry 컴포넌트가 정적 메시나 충돌 메시를 반사체로 등록하고 
	  물리 재질을 음향 재질로 바꾼다.
- **확인하지 못한 것**
	- 내부 BVH가 인스턴싱을 쓰는지, 어떤 가속 구조인지는 공개 문서에서 찾지 못했다. 
	- 위 항목은 Geometry API의 공개된 동작만 적은 것이다.
	
- **한계 (학술 연구 보고)**
	- 실시간 반사에서 전송되는 ray 수와 실시간 오라리제이션 연산량이 주요 부담이다.
	   [Springer 비교 연구](https://link.springer.com/article/10.1007/s10055-021-00589-0)


> [!tip] 요약
> Wwise는 "엔진이 준 삼각형을 확률적 ray tracing과 image source로 나눠 처리"하는 쪽이다.
>  장면을 인스턴스 단위로 관리하는지는 공개되지 않았다.

## 12.3 Project Acoustics (Microsoft)

- **접근**
	- 파동 기반 시뮬레이션을 오프라인에서 돌려 결과를 베이크하고, 
	  런타임에는 가벼운 데이터로 음향을 재현한다. 
	- 조명 베이크와 비슷한 개념이다. Microsoft는 레이 기반 방식이 회절
	  (소리가 물체 주위를 도는 현상)을 놓친다고 설명한다. [Microsoft 개요](https://learn.microsoft.com/es-mx/gaming/acoustics/what-is-acoustics)
	
- **베이크 흐름**
	- 개발자가 음향에 영향을 줄 지오메트리를 고르고, 복셀화한 데이터를 Azure로 보내 
	  음향 에셋을 받는다. 런타임은 그 에셋을 로드하고 소스별 제어를 적용한다. 
	- 같은 개요에 따르면 결과는 occlusion, portal, reverb 같은 DSP 파라미터로 바뀐다.
	
- **런타임 BVH 여부**
	- 공개 자료에서 런타임 레이 질의와 BVH 인스턴싱을 쓴다는 근거는 찾지 못했다. 
	  Embree 사용 여부도 확인하지 못했다.
	
- **주의**
	- 공식 개요 페이지는 이번 조사에서 본문을 가져오지 못했다. 
	- 위 내용은 검색 결과 요약과 공개된 설계 설명을 바탕으로 했다. 
	- 세부 구현은 Microsoft의 원문 문서로 다시 확인해야 한다.



> [!tip] 요약
> Project Acoustics는 "ray 구조를 실시간으로 키우는" 방식이 아니라 "파동 계산을 미리 하고 
> 결과를 가볍게 재생하는" 방식이다. 
> 그래서 BLAS/TLAS 같은 런타임 가속 구조가 핵심이 아니다.


## 12.4 세 시스템 비교

| 항목 | Steam Audio | Wwise Spatial Audio | Project Acoustics |
|---|---|---|---|
| 기본 방식 | 실시간 ray tracing + 베이크 probe | 확률적 ray tracing + image source | 파동 시뮬레이션 베이크 |
| 장면 표현 | StaticMesh + InstancedMesh (서브 씬 + 변환) | Geometry 삼각형 (재질 포함) | 복셀화된 지오메트리 |
| 인스턴싱 (BLAS형 재사용) | **있음** (공개 문서와 소스로 확인) | 공개되지 않음 | 공개되지 않음 |
| 움직이는 물체 | 강체 변환만, 커밋 단위 갱신 | 엔진 쪽 메시 갱신 의존 | 베이크 중심이라 제한적 (공개 자료 근거 부족) |
| 가속 구조 | Default / Embree / Radeon Rays / Custom | 공개되지 않음 | 공개되지 않음 (Embree 사용 여부 미확인) |
| 회절 | 지원 (세부 방식은 이번 조사에서 확인하지 못함) | Geometry 기반 회절 지원 | 파동 계산에서 자연스럽게 나옴 |

## 12.5 출처

- Steam Audio C API 문서: https://valvesoftware.github.io/steam-audio/doc/capi/scene.html
- Steam Audio v2.0-beta.17 릴리스: https://github.com/ValveSoftware/steam-audio/releases/tag/v2.0-beta.17
- Wwise 2019.2 발표: https://www.audiokinetic.com/en/community/blog/wwise-2019.2/
- Wwise Spatial Audio Part 2 (Diffraction): https://blog.audiokinetic.com/en/a-wwise-approach-to-spatial-audio-part-2-diffraction/
- Wwise Spatial Audio Part 3 (Beyond Early Reflections): https://www.audiokinetic.com/en/community/blog/a-wwise-approach-to-spatial-audio-part-3-beyond-early-reflections/
- Microsoft Project Acoustics 개요: https://learn.microsoft.com/es-mx/gaming/acoustics/what-is-acoustics
- Project Acoustics 발표 기사 (Windows Central): https://www.windowscentral.com/xbox-series-x-project-acoustics-audio-ray-tracing-revealed
- Wwise와 Project Acoustics 비교 연구 (Springer): https://link.springer.com/article/10.1007/s10055-021-00589-0

---

# 13. 정리

![BLAS와 TLAS의 역할을 한 장으로 요약](blas_tlas_02_two_level.svg|700)

| 질문 | BLAS | TLAS |
|---|---|---|
| 무엇을 담는가? | 객체의 삼각형 | 인스턴스(BLAS + 변환) |
| 어느 좌표계인가? | 객체 로컬 | 월드 |
| 누가 만드는가? | 모델당 1번 | 장면당 1개 |
| 언제 바뀌는가? | 거의 안 바뀜 | 물체가 움직이면 바뀜 |
| 주된 역할 | 정확한 삼각형 교차 | 빠른 인스턴스 후보 걸러내기 |

> **한 문장 정리:** BLAS는 "모양을 한 번 정리해 두는 곳"이고, TLAS는 "그 모양을 어디에 놓을지 관리하는 곳"이다. 둘을 나누면 같은 모양을 수많은 곳에 싸게 쓸 수 있고, 움직이는 것은 가벼운 쪽만 갱신하면 된다.

---

## 참고

- [[graphics_BVH|BVH, Octree 분석]] : BVH 기본 개념과 SAH
- [[algo_00_overview|알고리즘 학습 지도]]
- DirectX Raytracing (DXR) 및 Vulkan `VK_KHR_acceleration_structure` 사양의 Acceleration Structure 항목

---

