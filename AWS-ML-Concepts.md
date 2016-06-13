#1. Machine Learning 이란
 
## 목적 
Data-Driven Decision  

## 동작방식   
- ML 알고리즘이 데이터에서 패턴을 찾고, 학습해서, 수학적 모델을 만들어 미래를 예측  
  ( 분석을 뛰어넘어 예측의 수준까지 확장 )  

- 필요한것 : 데이터, 알고리즘, 모델

#2. ML을 통해 풀 수 있는 문제 유형

## 둘중 하나 선택 ( Binary Classification )  

- 고객이 이 제품을 살것인가 사지 않을것인가?  

- 메일이 스팸인가 아닌가?  

- 이 사진이 책인가 동물인가?  

- 이 리뷰가 사람이 썼는가, 로봇이 썼는가?  

## 여러개 분류 ( Multiclass Classification )  

- 이것이 책인가, 영화인가, 옷인가?  

- 이 영화의 장르가 로맨틱인가, 다큐멘타리인가, 스릴러인가?  

- 이 고객에게 가장 인기좋은 카테고리가 무엇인가?  

## 회귀 분석  ( Regression Classification )  

- 내일 서울 온도가 몇도시가 될지  

- 어떤 상품이 얼마나 팔릴지  

- 이 application 사용 후 며칠만에 이 사용자가 이탈할지  

- 이 집이 얼마에 팔릴지  

#3. ML을 언제 사용하나

## ML을 사용하기 좋은 상황  

- Rule을 적용 할 수 없거나, 변수가 너무 많아서 정밀하게 만들어야 하는 경우  
 
## ML을 쓰지 말아야 할 때  

- ML 없이도 명확히 해결가능한 문제 ( 룰, 계산, 해결방법이 가시적인 경우 )  


#4. ML application 만들기

## 일반적인 스텝

1. 명확한 정의 : 입력변수, 모델이 예측해서 내놓을 답  

2. 데이터 수집 ( Collect, Clean, Prepare ) : 데이터의 quality가 중요  

3. ML 알고리즘에 데이터를 feed해서 학습  

4. 학습된 모델을 사용해서 새로운 데이터들을 적용해서 결과 예측  

## 문제규정하기 ( Formulating the problem )  

- 문제가 둘중 하나선택문제인가, 여러개를 분류것인가, 회귀분석문제인가를 명확히 한다.  

  예) 물건을 만들 때 얼마나 많은 물건을 만들어야 하는가에 대한 판단을 ML로 한다면  
      여러가지의 접근법이 있다. ( 얼마나 팔릴것인가?(회귀분석), 10개이상팔릴것인가?(binary) )  

- 되도록 문제를 간단하게 하고, 가장 간단한것을 타겟으로 해라.  

- 어떤 타겟이 나에게 가장 간단하게 의미가 있는지를 결정하는 것이 매우 중요하다.   
  (답하지 않는 모델이 될 수 있다..)  


## Labeled 데이터 모으기 ( Collecting Labeled Data )  

- Labeled Data : 목표로 하는 답이 기술된 데이터  

- Supervised ML 알고리즘은 이 Labeled Data로 부터 학습한다.  

- 데이터가 꼭 포함해야 하는 두가지 : **The Target(answer), Variables/Features(변수들)**

- 만약, 이메일 분류의 문제라면 target은 이 메일이 spam 인지 아닌지를 나타내는 값이다.  
  그에 비해 variables가 될 수 있는 것은, 보낸사람 주소, 제목, 내용, 전송시간, 그 전의 이력

- 이 labeled form의 데이터를 모으는것이(때로 가공하는 것이) ML에서 제일 중요한 단계이기도 하다

- 데이터들의 대표성(너무 치우치지 않은지)도 검토해야 한다.

## 분석하기 ( Analyzing Your Data )

- ML 알고리즘에 데이터를 제공하기 전에, 전체 데이터에 대한 조사가 필요하다.

- 조사하는 유효한 방법은 summarize와 visualize 이다.

- 데이터의 품질이 모델의 예측신뢰도를 결정한다.

- 분석을 할때는 아래 두가지를 고려한다.
     
  데이터의 요약 - 데이터의 분포를 파악하고 (치우치지 않았는지)와 적절한 데이터인지  
  데이터의 인과관계 - variable과 target의 연관성을 아는것이 중요하다.    
  _AWS에서는 data source에 대한 review에서 데이터 분석결과를 볼 수 있다._
    
## 변수 가공하기 ( Feature Processing )

- 변수가 더욱 의미가 있도록 가공하는 것을 "Feature Processing"이라고 한다.  

- 예를 들면, 특정 이벤트가 발생한 날짜나 시간은 이미 지나가서 다시오지 않을 것이므로   
  미래예측에는 도움이 되지 않는다. 이런 경우, 시간은 하루중에 언제로, 날짜는 요일 또는  
  월로 바꿀 수 있다.    

- 몇가지 예를 들면 아래와 같다.    

 . 값이 비어있거나 유효하지 않은 값을 의미있는 데이터로 바꾼다. (중간값이 일반적이다.)  

 . 다른 변수와 Cartesian Product 한 결과를 변수로 잡는다.  

   `(도시,위성도시,농촌) 과 (서울, 경기도, 강원도) 가 있다면 서울_도시, 서울_위성도시 같은 9개의 변수로 구체화 할 수 있다.`

 . 개별 숫자값들과 목표값은 linear하지 못한 경우가 많은데, 이를 category화 해서 linear하게 만든다.  

 . Domain-Specific Feature : 가로,세로,높이 변수가 있으면 이를 곱해서 용량이라는 새변수를 만든다.  

 . Variable-Specific Feature : 값이 텍스트인 경우, unigram이나 bigrams로 values를 나눌 수 있다. 

    ```
    문장 : "the fox jumped over the fence"
    Unigrams "the","fox","jumped","over","the","fence"  
    Bigrams : "the fox", "fox jumped", "jumped over", "over the", "the fencse"  
    ```

## 데이터 나누기 ( Training vs Evaluation )

- Evaluation : 만들어진 모델의 quality를 측정하는 행위

- 보통 70%~80%는 Training용으로 20%~30%는 evaluation용으로 데이터를 나눈다.

## 모델 트레이닝 ( Training The Model ) 

- ML 알고리즘에 trainig 데이터를 줘서 모델을 만든다.

### Linear Models            
   
- 수많은 모델이 있지만 아마존 ML은 Linear Model을 사용한다.

- Linear Model은 target이 feature들의 linear combination으로 나타난다.

- 예를 들어 Target이 보험계약체결할 건수이고 variable이 나이와 소득이라고 하면  
  간단한 linear model은 다음과 같다.

  `Eatimated Target = 0.2 + 5*age + 0.0003*income`

### Learning Algorithm           

- 알고리즘이 하는일은 모델에 필요한 weight를 배우는 것인데, weight란 모델이
  배우고 있는 패턴이 데이터의 관계를 얼마나 잘 반영하느냐의 정도이다.

- 러닝 알고리즘은 loss function과 optimization technique을 가지고 있다.

- loss란 모델이 예측한 target값이 실제와는 다를때 발생하는 일종의 penalty다

- optimization technique는 이 loss를 줄이는 방법을 계속 찾는것이다.

### Training Parameters

- Amazon ML은 hyperparameter 또는 training parameter라는 입력을 통해  
  모델의 quailty를 control하는 방법을 제공하고 있다.

1. Learning Rate
. AWS에서 자동으로 선택해줌  

2. Model Size
. 최종 모델의 사이즈  
. 너무 작게하면 모델의 품질이 안좋아 질 수 도 있음  

3. Number of Pass
. 데이터 access의 빈도 ( 하나의 record를 몇번 watch할것인지 )  
. 작은 데이터는 pass를 많이, 많은 데이터는 적게 하는걸로.  
. 일반적으로는 pass가 많으면 모델이 정확해진다.  

4. Data Shuffling
. 데이터 섞기  
. 쏠려있는 데이터에 의해서 ML이 의도와 다르게 학습할 수 있다.  

5. Regulation
. Regulation은 model이 overfitting되는것을 막는다.  
  (데이터에 대해서 generalize하지 않고 memorize하는 결과)  
. 방법은 너무 강한 weight value에는 약각의 penalty를 부여하는 것이다.  

## 모델 정확성 측정 ( Evaluating Model Accuracy )
- 만들어진 ML이 처음보는 데이터에 대해서 잘 예측을 하는지 Check하는 행위
- ML task 종류에 따라 아래 3가지의 방식이 있다.

### Binary Classification
![Score Distribution for BCM](https://s3.ap-northeast-2.amazonaws.com/ryu0609/mlconcepts_image2.png)
- Binary Classification의 output은 예측점수(prediction score)이다.
- 주어지는 cut-off에 따라 positive class,negative class로 나눠진다.
- 예측결과는 총 4개의 영역으로 나눠진다.  
  True- Positive : 실제 True를 True로 예측  
  False-Positive : 실제 False를 True로 예측  
  True -Negative : 실제 True를 False로 예측  
  False-Negative : 실제 False를 False로 예측  
- 품질 측정 척도는 아래와 같이 다양하다.  
  Accuracy  : 정확도 ( true를 true로 false를 false로 예측하는 능력 )  
  Precision : 정밀도 ( true라고 예측한 것들중에 진짜 true의 빈도 )  
  Recall    : true를 true라고 예측하는 능력   
  False Positive Rate  
- 각 어플리케이션의 용도에 따라 척도의 중요도가 다르다. 


### Multiclass Classification
![Confusion Matrix for a MCM](https://s3.ap-northeast-2.amazonaws.com/ryu0609/mlconcepts_image3.png)

- Binary Classification과는 다르게 cut-off는 필요없다.
- 결과가 가장 높은 점수를 얻은 class명이다.
- 특정 점수 이상의 높은 점수를 받는 경우만 예측치로 사용하고자 할때는
  cut-off설정할 수 있다.
- multiclass 에서는 위 confusion matrix를 review하는게 유용하다.
- confusion matrix를 통해 각 class별로 정답율/오답율을 쉽게 볼 수 있다.


### Regression
![Distribution of residuals for a Regression model](https://s3.ap-northeast-2.amazonaws.com/ryu0609/mlconcepts_image4.png)

- Regression task에서는 목표값과 추정치의 거리를 나타내는 RMSE(root mean squre error)  
  를 사용해서 모델의 정확성을 측정한다.
- 보통은 residuals를 살펴본다.
- residuals는 실제값과 추정치의 차이를 나타낸다.
- positive residual은 예측치보다 실제값이 큰 경우이고 negative는 그 반대이다.
- 좋은 모양은 위처럼 벨모양이다.

## 모델 정확성 개선하기 ( Improving Model Accuracy )

- 모델을 만들고 계속 개선하기를 원한다면 아래 과정을 반복하라.
. Training Data 계속 모으기
- Feature Processing 더 나은 variable을 추가하거나 만들기
- learning algorithm의 training parameter를 바꿔본다.

### Underfitting vs. Overfitting
![](https://s3.ap-northeast-2.amazonaws.com/ryu0609/mlconcepts_image5.png)

- underfitting : training data에 대해서 예측치가 불량할때
- overfitting : training data에 대해너는 너무나 잘 맞지만 evaluation data에서는 불량할때

- underfitting일 때는 input variables와 target사이의 관계 강화할 수 있는 방향으로
  개선을 해야한다. ( 새로운 feature를 넣거나, n-gram을 늘이거나 하는 등의 강화)
- overfitting일 때는 좀 더 loose하게 만들어 줘야한다.
  ( feature combination을 좀 더 적게 가져간다든가, n-gram을 줄이거나 하는..)

## Using the Model to Make Predictions

### Bulk Predictions
- low-latency 환경 : 급합지 않게 배치로 실행
- 예를 들어 모든 고객에 대해서 다음 프로모션에 응할 score

### Online Predictions
- high-latency 환경 : one-by-one으로 처리
- 예를 들어, 이 메일이 스팸인가 아닌가?

## Retraining Models on New Data
- 정확하게 모델이 예측하기 위해서는 자기가 배운 데이터와 비슷한게 실제여야한다.
- 하지만 시간이 지나면 실제 데이터의 분포가 바뀌게 되고, 모델은 부정확해진다.
- 그래서, 새로운 데이터로 계속적인 학습이 필요하다.
