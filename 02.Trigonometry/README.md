# 02. Trigonometry (삼각함수)

학습일: 2026-12-03

## 1. 기본 개념

단위원은 원점을 중심으로 반지름이 1인 원입니다. +X축을 0도로 정하면 각도 θ에 해당하는 XY 평면 좌표는 (cos θ, sin θ)입니다. 반지름을 곱하면 원하는 크기의 원 위의 점을 구할 수 있습니다.

$$P=(r\cos\theta,r\sin\theta)$$

Unity 2D는 일반적으로 XY 평면과 Z축 회전을 사용합니다. 이번 탄막과 리사주 실습은 XZ 평면을 사용했습니다.

### 라디안과 도

$$180^\circ=\pi\text{ rad},\qquad 360^\circ=2\pi\text{ rad}$$

```csharp
float rad = degree * Mathf.Deg2Rad;
float deg = radian * Mathf.Rad2Deg;
```

`Mathf.Sin`, `Mathf.Cos`, `Mathf.Tan`은 라디안을 입력받습니다.

## 2. 주기적 진동

$$y=A\sin(2\pi ft+\phi)$$

| 변수 | 의미 |
| --- | --- |
| A | 진폭: 중심에서 최대 변화량 |
| f | 주파수: 초당 반복 횟수(Hz) |
| t | 경과 시간(초) |
| φ | 위상: 시작 각도(라디안) |
| T = 1/f | 주기: 한 번 반복하는 데 걸리는 시간(f > 0) |

진폭을 증가시키면 이동 범위가 커지고, 주파수를 증가시키면 반복이 빨라집니다. 위상은 진동의 시작 상태를 변경합니다.

```csharp
float offset = amplitude * Mathf.Sin(
    2f * Mathf.PI * frequency * time + phase * Mathf.Deg2Rad);
transform.localPosition = startPosition + Vector3.up * offset;
```

`startPosition`을 고정해야 진동이 누적되지 않습니다. 위상을 오브젝트마다 다르게 설정하면 순차적인 부유 연출을 구현할 수 있습니다.

## 3. Atan2 — 방향 각도 구하기

`Atan(y/x)`는 기울기로 각도를 구하지만 나눗셈 과정에서 각 성분의 부호를 구분할 수 없습니다. 예를 들어 (3, 3)과 (-3, -3)은 모두 기울기가 1입니다.

| 구분 | Atan | Atan2 |
| --- | --- | --- |
| 입력 | y/x | y, x |
| 반환 범위 | -π/2 ~ π/2 (끝값은 극한) | -π ~ π |
| 사분면 구분 | 제한적 | 4사분면 구분 가능 |

```csharp
Vector2 direction = target.position - transform.position;
if (direction.sqrMagnitude > 0.000001f)
{
    float angle = Mathf.Atan2(direction.y, direction.x) * Mathf.Rad2Deg;
    transform.rotation = Quaternion.Euler(0f, 0f, angle);
}
```

스프라이트가 +X축을 기본 방향으로 사용할 때의 예제입니다. +Y축을 기본 방향으로 사용하면 각도에서 90도를 빼야 합니다. Atan2는 정규화가 필요 없으며 영벡터에는 유효한 방향이 없습니다.

## 4. 실습 — 부채꼴 탄막

중심 각도를 기준으로 전체 각도 범위에 탄막을 균등하게 배치합니다. 일반 부채꼴은 탄막 수보다 간격 수가 하나 적습니다. 360도에서는 시작 방향과 끝 방향이 겹치므로 탄막 수로 나눕니다.

```csharp
// 전방이 수평인 XZ 평면, fanAngle은 0~360도, total은 1 이상
private Vector3 CalculateFanDirection(int index, int total)
{
    float centerAngle = Mathf.Atan2(
        transform.forward.z, transform.forward.x) * Mathf.Rad2Deg;

    if (total <= 1)
        return transform.forward;

    float angleStep = fanAngle >= 360f
        ? fanAngle / total
        : fanAngle / (total - 1);

    float angle = centerAngle - fanAngle / 2f + angleStep * index;
    float rad = angle * Mathf.Deg2Rad;

    return new Vector3(Mathf.Cos(rad), 0f, Mathf.Sin(rad));
}
```

### 문제 및 개선

초기 코드에서 `fanAngle /= (total - 1)`로 전체 범위 필드에 간격을 재대입했습니다. 시작 각도가 잘못 계산되고 호출할 때마다 전체 범위가 감소하는 문제가 발생할 수 있었습니다. 전체 범위는 유지하고 지역 변수 `angleStep`을 사용하도록 수정했습니다.

예: 중심 90°, 전체 120°, 5발 → 간격 30° → 30°, 60°, 90°, 120°, 150°.

## 5. 실습 — 리사주 곡선 (Lissajous Curve)

X와 Z에 서로 다른 진폭, 주파수, 위상을 적용하면 복합적인 진동 경로를 만들 수 있습니다.

$$x=A_x\sin(2\pi f_xt+\phi_x)$$

$$z=A_z\sin(2\pi f_zt+\phi_z)$$

```csharp
private Vector3 CalculateLissajousPosition(float time)
{
    float posX = amplitudeX * Mathf.Sin(
        2f * Mathf.PI * frequencyX * time + phaseX * Mathf.Deg2Rad);
    float posZ = amplitudeZ * Mathf.Sin(
        2f * Mathf.PI * frequencyZ * time + phaseZ * Mathf.Deg2Rad);

    return initialPosition + new Vector3(posX, 0f, posZ);
}
```

### 문제 및 개선

초기 코드에서 계산 결과를 `initialPosition`에 재대입하여 기준 위치가 호출마다 변경되었습니다. 삼각함수로 계산한 값은 프레임별 이동량이 아니라 기준 위치에서의 변위이므로, 기준 위치는 유지하고 새 위치만 반환하도록 수정했습니다.

## 6. Unity API 요약

| API | 입력 / 역할 |
| --- | --- |
| `Mathf.Sin(rad)` | 라디안 → 사인값 (-1~1) |
| `Mathf.Cos(rad)` | 라디안 → 코사인값 (-1~1) |
| `Mathf.Atan2(y, x)` | 벡터 성분 → 라디안 |
| `Mathf.Deg2Rad` | 도 → 라디안 변환 상수 |
| `Mathf.Rad2Deg` | 라디안 → 도 변환 상수 |
| `Mathf.PI` | 원주율 |
| `Quaternion.AngleAxis(deg, axis)` | 축과 각도로 회전 생성 |
| `Quaternion.LookRotation(direction)` | 로컬 Z축이 방향을 향하는 회전 생성 |
| `Quaternion.Euler(x, y, z)` | 도 단위의 축별 각도로 회전 생성 |

```csharp
// 2D Z축 회전: 두 코드는 같은 회전을 표현합니다.
Quaternion a = Quaternion.AngleAxis(45f, Vector3.forward);
Quaternion b = Quaternion.Euler(0f, 0f, 45f);
```

## 학습 회고

- Sin/Cos는 각도로부터 방향이나 위치를 계산하고 Atan2는 방향으로부터 각도를 계산합니다.
- 진폭, 주파수, 위상을 조절하여 하나의 공식으로 다양한 연출을 구현할 수 있습니다.
- 두 실습에서 발생한 공통 문제는 계산에 필요한 원본 데이터를 변경한 것이었습니다. 계산 메서드는 가능하면 기준값을 유지하고 결과만 반환하도록 설계합니다.
- 원형 배치, 마법 투사체 회전, 부유 및 진동 효과 등 필요한 연출에 삼각함수를 활용할 수 있습니다.

위 코드는 학습용 예제로 필요한 필드와 호출부가 존재한다는 전제이며 독립적인 Unity 프로젝트에서 실행 검증한 코드는 아닙니다.
