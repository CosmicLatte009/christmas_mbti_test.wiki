## **1. 배포 build command 에러 나는 경우**

1. **환경 변수 설정**

   netlify 사이트에서 [site settings]-[Build & deploy]-[Build settings] 의

   [Key]와 [Value] 설정.
   (이번에 필수는 아니었다.)

    </br>

2. **Cl=false npm run build 설정**

   netlify 사이트에서 [site settings]-[Build & deploy]-[Build settings]의 [Build command] 에

   `Cl=false npm run build` 입력.

   [Build command]과 [Publish directory]는 내 애플리케이션의 netlify.toml 파일 내용과 동일해야한다.

    </br>

3. **netlify.toml 파일 설정**

   ```
   [build]
   publish = "build"
   command = "Ci=false npm run build"
   ```

   내 애플리케이션의 public 폴더 내에 넣는다.

    </br>

## **2. 배포 후 404 에러가 뜨는 경우**

</br>

`_redirect 파일` 생성하여 내 애플리케이션의 public 폴더 내에 넣는다.

어떠한 경로로 들어와도 (/\*), 200 상태코드를 내려주며, index.html 파일을 렌더해주는 파일.

```
/* /index.html 200
```

</br>

## **3. Netlify 배포에서 마주치는 문제 및 용어들**

- **왜 배포 후 새로고침했을 때 404에러가 뜰까?**

  > 데이터를 랜딩페이지에서 받아왔다가 다른 페이지로 옮긴 후 새로고침하는 바람에 받아왔던 데이터가 날아간 상태로 옮겨진 페이지가 다시 렌더링 되기 떄문.

- **Build command란?**

  > build를 해야지 배포가 가능한 파일로 만들 수 있는데, 이를 구현하기 위한 코드를 어떻게 할 것인지를 작성해줘야 한다.

- **npm run build란?**

  > package.json의 scripts에 있는 명령어를 가져온 것. 다르게 설정한 경우, netlify에도 다르게 설정한 것을 알려주는 과정이 필요하다.

- **"Cl="란?**

  > Netlify에서는 그냥 npm run build를 하면 제대로 작동하지 않기 때문에 "Cl="를 붙여줘야 한다.

- **환경변수의 용도**

  > 배포하고 페이지 주소도 제대로 생성됐는데, api key를 받아오지 못하고 url만 받아오는 401 error가 발생하는 경우에 설정해주면 해결할 수 있다.
  > netlify 사이트에서 [Environment]에 프로젝트에서 사용하는 api key를 설정한 후, [Deploys]-[trigger deploy] 클릭.