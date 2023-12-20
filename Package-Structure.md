## 계층형 패키지 구조 vs 도메인형 패키지 구조
- 다음과 같은 이유로 계층형 패키지 구조를 선택하였습니다.
    - 관련된 코드들이 응집해 있는 장점이 있어 어떤 기능을 구현하려고 할 때, 쉽게 코드를 찾을 수 있습니다.
    - 각 도메인 모듈이 독립적으로 개발되기 때문에 팀 작업에 용이합니다.

## 패키지 구조
크게 `domain`, `global` 으로 나누어져 있습니다.
- `domain` 패키지에는 도메인 별로 패키지를 구성하고, 그 내부에는 해당 도메인에 대한 controller, service, repository가 존재합니다.
- `global` 패키지에는 프로젝트 전체에서 사용되는 클래스들이 존재합니다.
```
miml
    ㄴ domain
    |   ㄴ artist                                    #
    |   ㄴ auth                                      # 인증 관련 디렉토리
    |   ㄴ friendship                                # 친구 관련 디렉토리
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
