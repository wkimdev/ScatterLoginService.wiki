# 워크플로우..
<img width="1003" alt="스크린샷 2019-04-24 오후 3 24 26" src="https://user-images.githubusercontent.com/32521173/56636894-1a656380-66a5-11e9-9941-7e2dc19b631b.png">


  

# scatter desktop
- 로그인시, 로그인 기록(최초 로그인 아님)/backuplocation 존재할 경우 home 화면으로 이동  
  
  
## privateKey는 어떻게 인증하는지 ?  
- eosjs의 validPrivateKey plugin interface로 실제로 값을 저장하는게 아니라 키값의 유효성만 인증한뒤 account 정보를 반환해준다 
- (scatter web extension 동일)  

#### 인증 과정?/그래서 결국 어떻게 인증이 이루어 지는지...
- getIdentity가 된다음에 signature provider가능 
- scatter web extion과 다르게 manage identity라는 버튼이 따로 떨어져 있고, 여기엔 identity에 대한 디테일한 정보를 입력할 수 있는 폼이다.(location, firstname, lastname..etc)
- 이 폼에 대한 테스트는 아직 진행하지 못했다..
- 로그인 인증은 내가 import한 키에 대해, 브라우저에서 로그인요청시 팝업창이 뜰때 리스트가 나오고, 아래의 설명과 같은  경우에 manage identity가 어떻게 사용되는지 봐야하는데 테스트를 어디서 해봐야할지 알 수 없어서 일단 pass..   

> “ Scatter를 사용하려면 여기에 필요한 것은 없지만, 배송 주소가 필요한 쇼핑 응용 프로그램을 사용할 때와 같이 
 Scatter에 연결하는 일부 응용 프로그램에서는 필요할 수 있습니다. “  

#### keyname 이란?
- ex) Key-I2YXXbNKt6 : Key Name은 스캐터 데스크탑에 내가 알아볼 수 있도록 계정이름을 적는 곳/ 아무이름 상관없음..

#### Import key
- 데스크탑어플에서 import key를 할 시, 
  - 1) import private key as text, 2) from hardware wallet, 3) from a QR Code 로 선택할 수 있다. 
- 소스코드에 `Ledger Nano S`를 import하는 부분이 있다. 
- hardware지갑에서 import시에 ledger nano s, Scatter/LiquidEOs 에서 import 시킬 수 있다.   


    
## publicKey는 어떻게 인증?
- electron.js로 구현한 서비스, scatter설정중에 data path설정이 있는데 데스크톱 경로에 (os마다 다름) 저장해준다.
- (/Users/doublechain/Library/Application Support)
- keys & blockchians 값도 위의 경로에서 불러와 keychain에서 조작하는 것 같다. 위 경로의 데이터 전부 지우고 나서 다시 어플 실행하면 정보들이 초기화 됨.
- electron는 플랫폼에 따라 디렉토리를 반환해주는 app.getPath가 있다. 
- storageService에서 `const dataPath = remote.app.getPath('userData');` 구문 존재  
- electron-store 라는걸 이용해서 app.getPath('userData'). 이런식으로 json 데이터를 저장
- electron-store설명 ==> Simple data persistence for your Electron app or module - Save and load user preferences, app state, cache, etc  
- 이걸로 데이터를 저장하고 getStore로 scatter storage에 저장해서 scatter.js 객체에서 꺼내쓸 수 있게 하는 것 같다. 

## 어플리케이션 어떻게 데이터를 유지하고, 데스크톱 앱과 dapp 은 데이터를 어떻게 주고 받는지? (electron data 유지 특성??, 트랜잭션이 어떻게 이뤄지는지??)  
- **electron특징** : 가장 중요한 것은 Electron에서 프로세스 간 통신은 ipcMain (주 프로세스에서)과 ipcRenderer (생성 된 모든 창에서)에 의해 수행된다는 것
- 소켓으로.. 커넥션을 계속 리스닝하고 있음
- 브라우저에서(dapp) 트랜잭션 요청이 들어오면 아래처럼 socket emit api, ApiService handler에서 요청 데이터를 받아 처리.    
  
```
   socket.emit('api', await ApiService.handler(Object.assign(request.data, {
     plugin: request.plugin
   })));
```

- handler에서 request받은 애를 action에 넣어서 뭔가 처리를 해야하는데..코드에서 못찾았다..;

## 계정 연결
- SocketService ==> GetCerts ==> applogin.vue 호출 
- ex) eostoolkit에서 계정 요청 버튼 클릭 ==> scatter socket connect 시도 ==> desktop app에서 신호가 들어오는지 기다리고 있다가(50005  리스닝) 커넥션 신호 accept ==> 계정정보 리스트를 보여주는 로그인 popup 띄움   
     
```
// scatter로부터 인증값 받음?
const getCerts = async () => {
  // Request나 Response와 같은 HTTP의 파이프라인을 구성하는 요소를 조작 가능 
  // Fetch : fetch 메소드는 페이지가 랜더링되기 전에 데이터를 스토어에 넣기위해서 사용, 
  // 컴포넌트의 데이터를 세팅하지 않는 점을 빼고는 data 메소드와 비슷
  return fetch('https://certs.get-scatter.com?rand=' + Math.round(Math.random() * 100 + 1))
    .then(res => res.json())
    .catch(() => console.error('Could not fetch certs. Probably due to a proxy, vpn, or firewall.'));
};
```
  
  
- **feedback : socket말고 더 있다는데 그 부분을 찾아야 함 ( dapp <==> browser )...**   
  
```
electron 을 이해
window fs로 받는거 
브라우저에서 뭔가 값을 또 저장하는게 있다고 한다 .. 
eostoolkit에서 socket으로만 받는다면 소켓 연결이 있는지 확인 
⇒ 찾아보니 Socket이 없음... 데탑어플이랑 연동하는데 소켓말고 또 있을 것 
```  
  
## electron.js 
- electron.remote :  메인 프로세스와 렌더러 프로세스(웹 페이지) 사이의 inter-process (IPC) 통신을 간단하게 한것. 메인 프로세스????? 
- Renderer Process에서 Main Process의 모듈을 사용이 가능하게 해주는 모듈

## 백업파일 만들기 테스트
- 파일구성 ⇒ object안에 iv, salt, ct key |SLT| 로 암호화된 값들이 주루룩 있음
- 안의 내용은 키값만 같고 암호화된 숫자문자는 달라짐
- 폴더명은 동일하게 생성됨

## permission기능
- scatter web이랑 같음. 로그인을 하면 login permission이 생기는거랑 같다. 
- 단 데스크탑 어플은 RIDL 랜덤 Id가 아닌 accounts provieded란 아래 로그인한 계정이름@active/owner가 표기되어 있다. 
- remove버튼을 누르면 로그인 퍼미션이 사라진다. 
  
## 데탑의 RIDL는?  
- 브라우저 익스텐션 어플과 다르게, randomId속성 주는건 없고, firewall 이라는게 있지만 아직 개발중이다.    
   
> RIDL Defender는 Scatter의 독점적 인 분산 방화벽 시스템입니다. 악성 웹 사이트, 응용 프로그램 및 계정으로부터 사용자를 보호 할 수 있습니다.






