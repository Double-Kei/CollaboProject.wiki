1. Private 표기 "_" -> "< >" 로 변경
    ```flutter
    _CustomerRegisterState -> State <CustomerRegister>
    ```

2. Context 에 의존하는 부분을 비동기로 변경
    ```flutter
    Navigator.pushReplacement(context, ~~);
    -> await Future.delayed(const Duration(microsecond: 100)).whenComplete(()=> Navigator.pushReplacement(context, ~~));
    ``` 