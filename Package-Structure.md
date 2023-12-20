## 계층형 패키지 구조 vs 도메인형 패키지 구조
- 다음과 같은 이유로 계층형 패키지 구조를 선택하였습니다.
    - 관련된 코드들이 응집해 있는 장점이 있어 어떤 기능을 구현하려고 할 때, 쉽게 코드를 찾을 수 있습니다.
    - 각 도메인 모듈이 독립적으로 개발되기 때문에 팀 작업에 용이합니다.

## 패키지 구조
```
miml
    ㄴ domain
    |   ㄴ artist                                    #
    |   ㄴ auth                                      # 인증 관련 디렉토리
    |   ㄴ friendship                                # 친구 기능 관련 디렉토리
    |   ㄴ mail                                      #
    |   ㄴ member                                    #
    |   ㄴ notification                              #
    |   ㄴ playlist                                  #
    |   ㄴ track                                     #
    ㄴ global
        ㄴ batch                                     #
        ㄴ config                                    #
        ㄴ exception                                 #
        ㄴ util                                      #
```