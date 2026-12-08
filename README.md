# 회원 특성에 따른 최적 운동강도 예측 DNN

나이, 키, 몸무게, 운동경력, 주당 운동빈도를 넣으면 심층신경망(DNN)이 12주 뒤 체지방 감소율과 근육량 증가율을 예측하고, 두 결과가 가장 커지는 운동강도(RPE)를 권장하는 웹 화면입니다. 예측 결과는 3D 인체 모형으로도 볼 수 있습니다.

- **바로 사용하기**: https://hyunluck.github.io/rpe-predictor/
- **분석 노트북(Google Colab)**: [코랩에서 열기](https://colab.research.google.com/github/hyunluck/rpe-predictor/blob/main/optimal_intensity_dnn.ipynb)

## 모델
- 입력 5개: 나이, BMI, 운동경력, 운동빈도, 운동강도(RPE)
- 은닉층 3개: 64, 32, 16 노드 (ReLU)
- 출력: 체지방 감소율, 근육량 증가율 (회귀) + 고반응군 여부 (분류)
- 학습된 가중치가 `index.html` 안에 들어 있어 브라우저에서 계산합니다. 입력한 정보는 어디에도 전송되지 않습니다.

## 자료와 한계
입력변수는 Kaggle 공개 자료 *Gym Members Exercise Dataset*(Vala Khorasani, 973건)에서 가져왔습니다. 작성자 설명에 따르면 이 자료는 실제 측정값이 아니라 현실적인 운동 기록을 본떠 생성한 자료입니다. 12주 체지방 감소율과 근육량 증가율은 운동과학 문헌의 용량-반응 관계로 만든 시뮬레이션 값입니다.

수업 프로젝트 시연이며, 운동 처방이나 의학적 조언으로 쓸 수 없습니다.
