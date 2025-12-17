```mermaid
gitGraph
   commit id:"init"
   branch develop
   checkout develop
   commit
   branch feature
   checkout feature
   commit
   commit
   checkout develop
   merge feature
   checkout main
   merge develop tag:"v1.0.0"

```

➡️ git, github flow 절충안

- `release` branch를 고려하였지만 아직 개발 중인 서비스이기 때문에 필요 없다고 판단
- `develop` branch를 `release` branch 처럼 사용

---

branch naming : 논의 중 