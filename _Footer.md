## 2019-03-29

TIL, Today I learned를 어디에 쓸까 고민하다가 여기서 쓰기로 했다.

### GIT

- 웹에서 새로운 빈 브랜치를 만들 수 있다. 그냥 브랜치 선택하는 부분에 text input이 있는데 거기에 사용할 브랜치 이름을 적고 진행하면 된다.
- 

### Express

- `express-generator`를 이용하면 쉽게 boiler plate를 만들 수 있다. 클라이언트 사이드에서는 리액트를 쓸 예정이므로 다음과 같은 옵션을 주면 적당해 보인다. `--git` 옵션은 gitignore 파일을, `--no-view` 옵션은 아무런 뷰도 사용하지 않음을, `--force`는 이미 폴더가 있어도 그냥 만들어버릴 것임을 의미한다.

```bash
npm install -g express-generator
express --no-view --git --force server-naw
```