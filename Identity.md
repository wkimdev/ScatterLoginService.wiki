# Identity  
- scatter는 private key를 내부에 저장하지 않고 public key를 통해 계정의 유효성을 인증한다.
- publickey로 eos interface를 통해 (proxy같이) 키값을 인증해 키값이 유효한지 확인한 뒤 account import를 가능하게 함.
- import시 active, owner key 둘다 임포트 가능하고 다른 randomId로 여러개 중복 생성이 가능하게 되어 있음.       
 
  

# Permissions
- 스캐터의 Permissions에선, 로그인을한 도메인과 RIDL id를 매칭한 기록이 남겨진다.
- 또한 dapp에서 내가 승인한 action name에 대한 기록도 남겨진다. 
![image](/uploads/43d22f45e35b3dded05025d2be17cb2c/image.png)  
    
  

# randomId(RIDL)
- 스캐터 자체 신원평판조회 시스템(Scatter & RIDL토큰)
- 토큰을 구매해야 시스템 이용가능(RandomId수정기능은 현재 비활성화)  

    
# 브라우저와 scatter 사이의 통신  
- scatter web extension에선 chrome storage를 통해 데이터를 저장하고(Extension-Streams) 데이터 요청이 들어왔을시 스토리지에 저장한 데이터를 응답해준다. 
- [Extension-Streams git](https://github.com/nsjames/Extension-Streams)  
  
  
# connection
## 단순한 scatter 커넥션  
- 스크립트 코드내에서 `const scatter = window.scatter;` 로 호출가능(권장하지 않는 방식)

## scatter classic(web-extension, desktop app, mobile) 커넥션 방식 
- 아래방식으로 커넥션  
  
```
ScatterJS.scatter.connect("Put_Your_App_Name_Here").then(connected => {
    // User does not have Scatter Desktop, Mobile or Classic installed.
    if(!connected) return false;

    const scatter = ScatterJS.scatter;
    -----------------------
    ^^^ See the section below about storing this in state.
    -----------------------

    window.ScatterJS = null;
    -----------------------
    ^^^ See the section below about nulling out the window reference
    -----------------------
});
```
  


## Reference
- https://get-scatter.com/docs/setting-up-for-web-apps



