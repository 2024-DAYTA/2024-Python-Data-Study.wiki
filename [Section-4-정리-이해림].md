## 회귀 알고리즘<br/>
회귀 모델의 지식 피라미드<br/>
* 기반지식(하위) - 데이터 전처리 - 학습 - 개선 - 활용(상위)<br/>

머신러닝 프로세스 중 문제정의할 때 회귀 모델 사용

- [ ] LinearRegression<br/>
x와 y가 어떠한 관계를 가지고 있는지 y = wx + b와 같은 수식을 찾아내 모델 형성<br/>
1. 가설 세우기 (w에 임의 값 넣어줌)
2. 가설과 실제 값의 차이 (y - H(x)) 이때 이들의 차이만 중요하지 음수인지 양수인지는 상관없음 cost function을 구하자 
3. 차이 줄이기 (cost function을 시각화(이차방정식) 하자 -> 비용이 최소화되는 지점, 이때의 w값이 중요)<br/>
![image](https://github.com/user-attachments/assets/9b7e065a-33cc-424e-a684-a52286f86101)

- [ ] 의사결정나무 회귀 알고리즘<br/>
조건을 만들고 분기를 만들고 최종적으로 예측한 값을 반환 (범주형식) 
![image](https://github.com/user-attachments/assets/54558bf8-2218-47cd-af33-ecc6d2b83177)<br/>

## 회귀 모델의 평가 방법<br/>

- [ ] MSE<br/>
데이터간의 차이를 가지고 평가 <br/>
![image](https://github.com/user-attachments/assets/d2ce82cf-52b3-46e8-ac22-1d63234f478c)<br/>
   * 파란색: Mean 초록색: Squared 빨강색: Error

- [ ] 결정계수<br/>
![image](https://github.com/user-attachments/assets/7571171d-2cbb-4770-ba62-3cc7498c8f2e)<br/>

## 실습 - 보스턴 집값 예측<br/>
---PR---