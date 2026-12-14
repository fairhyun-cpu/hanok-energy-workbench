# Attic 열존 형상과 부피의 직접 검증

1008은 **바닥면적 1008m²**입니다. 42m × 24m 바닥의 면적입니다.
Attic의 부피는 **9953.805205m³**입니다.

기존 IDF에는 부피가 숫자로 명시돼 있어 SQL의 동일 값만으로는 독립적인 자동계산 검증이 아니었습니다.
이번에는 현재 기본 내보내기의 복사본에서 **Room과 Attic의 Ceiling Height, Volume, Floor Area를 모두 autocalculate**로 바꿔 EnergyPlus 24.2를 별도로 실행했습니다.
나머지 형상·재료·기상·공조 조건은 원본과 같습니다. 이 실행은 형상 확인용 겨울 설계일 24시간입니다.

| 비교 항목 | Room | Attic |
|---|---:|---:|
| EP 자동계산 바닥면적 | 1008.00m² | 1008.00m² |
| EP 자동계산 부피 | 4737.60000000m³ | 9953.80520501m³ |
| 실행 IDF 경계면의 좌표 적분 부피 | 4737.60000000m³ | 9953.80520500m³ |
| 최대 범위를 채운 직육면체 부피 | 4737.60m³ | 14381.38m³ |
| 실제 부피 / 최대 직육면체 부피 | 100.00% | 69.21% |
| Zone 하한 Z | 0.00m | 4.70m |
| Zone 상한 Z | 4.70m | 18.96724698m |
| Zone을 둘러싼 면 개수 | 6면 | 47면 |
| 미대응 모서리 | 0개 | 0개 |

Attic은 외기 지붕 28면 + 외벽 18면 + 실내 천장과 맞닿은 바닥 1면으로 둘러싸입니다.
T자 접합점에서 모서리를 분할한 후 총 96개 모서리 모두가 반대 방향의 면 2개와 맞물림을 확인했습니다.
EP 자동계산 부피와 실행 IDF의 좌표 적분 차이는 약 1.0×10⁻⁸m³입니다. 이는 계산 경로의 수치적 일치이며 실제 건축물의 측정 정확도를 뜻하지 않습니다.

## 화면은 어디서 가져왔는가

‘열존 입체·부피’의 입체와 단면은 독립 EP 실행이 출력한 **eplusout.dxf**의 좌표입니다.
면 이름으로 같은 실행의 SQL.Surfaces와 연결하고, ZoneIndex가 선택한 Zone인 열전달 경계면만 모았습니다.
차양, 다른 Zone, 임의의 직육면체 체적을 섞지 않았습니다.
DXF의 꼭짓점을 실행 IDF 원좌표와 대조했고 최대 거리는 0.00001m 미만입니다.
DXF는 좌표를 소수점 5자리로 출력하므로, 그 좌표로 다시 적분한 부피에는 약 0.001m³ 차이가 생깁니다. 입체 시각화와 단면 계산의 반올림 한계입니다.

- 높이 슬라이더: EP DXF 경계와 수평면을 교차해 포함되는 단면을 채웁니다.
- 수직 단면: X=0 또는 Y=0에서 실제 닫힌 경계의 윤곽을 보여줍니다.
- 직육면체 범위 비교: SQL의 X/Y/Z 최소·최대 범위만 점선으로 표시합니다.
- 원본 보기: Zone의 세 필드를 자동계산으로 바꾼 입력과 EP 종료 기록, 자동계산 SQL을 확인할 수 있습니다.

기존 8개 검증 실행의 열존 외피 좌표가 이 독립 실행과 같음도 확인했습니다.
기존 8건의 결과 파일과 원래 생성기·배포 사이트는 변경하지 않았습니다.

## 공기온도는 어떻게 계산하는가

네이티브 EIO의 실제 레코드는 `RoomAir Model,ATTIC,Mixing/Well-Stirred`입니다.
이 모델은 면별 열전달과 열수지를 계산하고, Attic 공기온도는 하나의 평균값으로 계산합니다.
3D 기류나 공간별 온도 분포를 푸는 CFD 해석은 수행하지 않았습니다.

## 재현과 원본

```powershell
python scripts/zone-audit.py
python scripts/zone-envelope.py
node scripts/check-zone-sections.mjs
node build.mjs
```

추가 독립 실행 원본은 `runs/zone-autocalculate/`, 파일 해시와 추출 근거는 `data/zone-envelope.json`, 묶음은 `zone-volume-evidence.zip`입니다.
단면 계산은 Room/Attic 각각 199개 높이와 두 수직 방향에서 폐합을 확인했습니다. 단면 면적을 높이에 따라 적분한 부피도 네이티브 좌표의 다면체 적분과 일치했습니다.

참고: [EnergyPlus 24.2 Zone의 Ceiling Height·Volume·Floor Area 계산](https://bigladdersoftware.com/epx/docs/24-2/input-output-reference/group-thermal-zone-description-geometry.html#field-volume-1).
