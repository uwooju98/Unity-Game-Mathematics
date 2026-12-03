# 01. Vector (벡터)

학습일: 2026-12-03

## 1. 기본 개념

스칼라는 크기만으로 표현되는 양이며, 벡터는 크기와 방향으로 표현되는 양입니다. 일반적인 자유 벡터는 출발 위치가 달라도 성분(방향과 크기)이 같으면 동일한 벡터입니다. 위치 벡터는 원점을 기준으로 위치를 표현합니다.

### 벡터의 크기 (Magnitude)

벡터의 길이는 시작점과 끝점 사이의 직선거리입니다. 속도 벡터에서는 속력, 힘 벡터에서는 힘의 크기를 의미합니다.

$$|v|=\sqrt{x^2+y^2+z^2}$$

```csharp
Vector3 v = new Vector3(3f, 0f, 4f);
float length = v.magnitude;    // 5
float sqrLen = v.sqrMagnitude; // 25
```

두 위치의 거리는 변위 벡터의 크기와 같습니다. 실제 거리가 필요하지 않다면 제곱근을 생략할 수 있습니다. 비교할 반경도 제곱해야 합니다.

```csharp
bool inRange = (target.position - transform.position).sqrMagnitude
               <= range * range; // range >= 0
```

## 2. 벡터 연산

### 2.1 덧셈과 뺄셈

대응하는 성분끼리 더하거나 뺍니다. 덧셈은 이동과 힘의 합성, 뺄셈은 상대 위치와 방향 계산에 사용합니다.

```csharp
Vector3 direction = target.position - transform.position;
transform.position += velocity * Time.deltaTime;
```

### 2.2 스칼라 곱

벡터의 각 성분에 같은 스칼라를 곱합니다. 양수는 방향을 유지하고, 음수는 방향을 반전하며, 0은 영벡터를 만듭니다. 크기는 스칼라의 절댓값만큼 변합니다.

### 2.3 정규화 (Normalization)

영벡터가 아닌 벡터의 방향을 유지하면서 크기를 1로 만드는 연산입니다.

$$n=\frac{v}{|v|}$$

```csharp
Vector3 v = new Vector3(3f, 0f, 4f);
Vector3 n = v.normalized; // (0.6, 0, 0.8), 원본 유지
v.Normalize();          // 원본 변경
```

Unity는 크기가 너무 작은 벡터를 정규화할 때 영벡터를 반환합니다.

### 2.4 대각선 이동 보정

직선 입력 (1, 0, 0)의 크기는 1, 대각선 입력 (1, 0, 1)의 크기는 약 1.414입니다. 정규화하지 않으면 대각선 이동이 약 41.4% 빨라집니다.

```csharp
Vector3 move = new Vector3(h, 0f, v).normalized;
transform.position += move * speed * Time.deltaTime;
```

아날로그 입력의 크기를 유지하려면 `Vector3.ClampMagnitude(move, 1f)`로 최대 크기만 제한할 수 있습니다.

## 3. 내적 (Dot Product)

두 벡터의 대응 성분을 곱해 더한 스칼라 값입니다.

$$A\cdot B=A_xB_x+A_yB_y+A_zB_z=|A||B|\cos\theta$$

두 벡터가 단위 벡터이면 내적은 cos θ와 같으며 결과 범위는 -1~1입니다.

| 내적 | 의미 (영벡터 제외) |
| --- | --- |
| 양수 | 예각, 전방 |
| 0 | 수직 |
| 음수 | 둔각, 후방 |
| 1 / -1 | 단위 벡터 기준 같은 방향 / 반대 방향 |

```csharp
float dot = Vector3.Dot(a, b);
float angle = Vector3.Angle(a, b); // Degree, 0~180
```

### 시야각 판정

전체 시야각이 120도이면 정면 기준 허용 각도는 60도입니다. 정규화된 두 벡터의 내적이 cos(60°) 이상인지 검사합니다.

```csharp
Vector3 delta = enemy.position - transform.position;
if (delta.sqrMagnitude > 0.000001f &&
    delta.sqrMagnitude <= range * range)
{
    float dot = Vector3.Dot(transform.forward, delta.normalized);
    float threshold = Mathf.Cos(60f * Mathf.Deg2Rad);
    if (dot >= threshold)
    {
        // 시야각과 거리 범위에 포함
    }
}
```

장애물 검사는 별도로 필요합니다. 실제 각도가 필요하지 않으면 내적과 임계값을 비교하여 역코사인 연산을 생략할 수 있습니다.

## 4. 외적 (Cross Product)

평행하지 않은 두 3D 벡터에 모두 수직인 새로운 벡터를 반환합니다.

$$A\times B=(A_yB_z-A_zB_y,\ A_zB_x-A_xB_z,\ A_xB_y-A_yB_x)$$

$$|A\times B|=|A||B|\sin\theta$$

외적의 크기는 두 벡터가 이루는 평행사변형의 넓이입니다. 순서를 바꾸면 방향이 반전되며 평행한 벡터 또는 영벡터와의 외적은 영벡터입니다.

### 좌우 판별

XZ 평면에서 `Cross(forward, toEnemy).y`가 양수이면 오른쪽, 음수이면 왼쪽, 0이면 정면 또는 정후방입니다. XY 평면에서는 Z 성분을 확인합니다(양수는 화면상 반시계 방향).

```csharp
Vector3 cross = Vector3.Cross(forward, toEnemy);
```

### 법선 벡터

삼각형의 두 변을 외적하고 정규화하여 표면에 수직인 단위 법선 벡터를 구합니다. 세 점은 일직선상에 있지 않아야 합니다.

```csharp
Vector3 edge1 = B - A;
Vector3 edge2 = C - A;
Vector3 normal = Vector3.Cross(edge1, edge2).normalized;
```

법선은 조명, 반사, 충돌 반응에 활용됩니다. 외적 순서에 따라 법선 방향이 달라집니다.

## 5. 내적과 외적 비교

| 구분 | 내적 | 외적 |
| --- | --- | --- |
| 결과 | float | Vector3 |
| 삼각함수 | cos | sin (크기) |
| 주요 용도 | 앞뒤, 각도 | 좌우, 법선 |
| 순서 변경 | 결과 유지 | 부호 반전 |

## Unity API 요약

| API | 의미 |
| --- | --- |
| `v.magnitude` | 크기 |
| `v.sqrMagnitude` | 크기의 제곱 |
| `v.normalized` / `v.Normalize()` | 정규화 |
| `Vector3.Dot(a, b)` | 내적 |
| `Vector3.Cross(a, b)` | 외적 |
| `Vector3.Angle(a, b)` | 사이각 (도) |
| `Vector3.Distance(a, b)` | 두 점 사이의 거리 |
| `Vector3.ClampMagnitude(v, max)` | 최대 크기 제한 |

## 적용 및 학습 회고

공격 범위는 거리와 내적을 조합하여 판정할 수 있습니다. 다만 공간 판정이 필요 없는 턴제 전투에서는 대상 리스트와 인덱스가 더 적합할 수 있습니다. 내적의 가중합 원리를 스탯 계산에 활용할 수 있지만, 코드에서는 의미가 분명한 개별 스탯 변수로 표현하는 것이 좋습니다. 필요한 문제에 맞춰 수학 연산을 선택하는 것이 중요합니다.
