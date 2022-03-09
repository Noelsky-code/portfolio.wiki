github.io 페이지에서는 history 를 이용한 pushstate를 허용하지 않는다.
즉 클라이언트 사이드에서 라우팅을 허용하지 않는다. 
그래서 react-router-dom 의 BrowserRouter 를 이용한 라우팅을 한 프로젝트를 github.io 페이지에서 배포하면 에러가 발생한다 
그 에러는 하위 페이지에서 라우팅을 못받아 내는 에러. 

이를 해결하기 위해서 HashRouter를 이용해야했는데 url에 해시 태그가 붙어서 부자연스럽다. 



[참고사이트](https://stackoverflow.com/questions/52024667/react-client-side-routing-with-react-router-on-gh-pages)
