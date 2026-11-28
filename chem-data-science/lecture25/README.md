# 화학데이터사이언스 · Lecture 25 — 손글씨 숫자 (MNIST) · 딥러닝

## Colab 에서 열기 (파일을 올릴 필요 없음)

| 노트북 | Colab |
|---|---|
| 실습 | [Open in Colab](https://colab.research.google.com/github/gwanyeong/my_projects/blob/master/chem-data-science/lecture25/%EC%A0%9C25%EA%B0%95_%EC%8B%A4%EC%8A%B5_GYJ.ipynb) |

- 링크로 연 다음 `파일 → Drive에 사본 저장` 을 하면 자기 드라이브에 저장된다.
- 데이터는 노트북의 `BASE` 주소 (이 저장소의 `data/` 폴더) 에서 바로 읽는다.

## data/

| 파일 | 내용 |
|---|---|
| `mnist_train.csv.gz` | 학습용 60,000 장 · 한 줄 = 정답 1 개 + 픽셀 784 개 (0 ~ 255) |
| `mnist_test.csv.gz` | 시험용 10,000 장 · 같은 형식 |

원본: MNIST (LeCun, Cortes, Burges) 를 CSV 로 바꾸고 gzip 으로 압축.
