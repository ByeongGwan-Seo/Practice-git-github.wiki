### 1. tracked와 untracked   
#### untracked file   
깃에서 한번도 버전 관리를 하지 않은 파일   
#### tracked file   
깃에서 한번이라도 버전 관리를 진행한 파일   
   
쉽게 말하면 깃에서 해당 파일을 추적하고 있는지 아닌지를 확인하는 척도가 되는 것.   
```
A: 너 왜 얘는 추적을 안해?
B: ??? 버전을 안 만들었는데(커밋을 한적이 없는데) 어떻게 추적해요? 
```
### 2. unmodified와 modified
#### modified와 unmodified  
파일 수정 후 ```git status``` 커맨드를 입력하면 ```Changes not stage for commit``` 메시지를 확인할 수 있다.   
이 상태가 파일이 **수정만 된** 상태인 modified 상태다. 여기서 ```git add```와 ```git commit``` 커맨드로 스테이징하고 (git status에서 ```Changes to be committed``` 확인할 수 있다.) 커밋까지 진행하면, 파일의 상태가 unmodified로 되돌아간 것을 확인할 수 있다.즉, modify의 여부는 파일이 수정된 상태인지만을 체크한다. 수정을 완료하고 이를 저장소에 커밋하면 수정된 내용이 반영된 것이므로 unmodified로 돌아가는 것이다.   

### 3. 정리   
track & untrack: Git이 해당 파일을 추적하고 있는가   
modified & unmodified: 해당 파일에 대한 수정이 진행되고 있는가.   