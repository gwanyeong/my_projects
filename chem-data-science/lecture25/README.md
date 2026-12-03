# 화학데이터사이언스 · Lecture 25 — 손글씨 숫자 (MNIST) · 딥러닝

실습 노트북에서 불러 쓰는 데이터 폴더.

## data/

| 파일 | 내용 |
|---|---|
| `mnist_train.csv.gz` | 학습용 60,000 장 · 한 줄 = 정답 1 개 + 픽셀 784 개 (0 ~ 255) |
| `mnist_test.csv.gz` | 시험용 10,000 장 · 같은 형식 |

원본: MNIST (LeCun, Cortes, Burges) 를 CSV 로 바꾸고 gzip 으로 압축.
