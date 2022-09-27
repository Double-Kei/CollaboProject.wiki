1. Change Private Signature : From "_" to "< >" 
    ```flutter
    _CustomerRegisterState -> State <CustomerRegister>
    ```

2. Change Async 
    ```flutter
    Navigator.pushReplacement(context, ~~);
    -> await Future.delayed(const Duration(microsecond: 100)).whenComplete(()=> Navigator.pushReplacement(context, ~~));
    ``` 