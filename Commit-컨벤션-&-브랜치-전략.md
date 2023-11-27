## Branch
- master: 메인 브랜치 (deploy)
- dev: 개발 브랜치 (development)
- feature/{기능}: 기능 별 브랜치
- hotfix-{버전}: hotfix 브랜치

## Branch 전략
1. feature/{기능}에서 각 기능별로 작업
2. 개발이 완료되면 dev 브랜치와 merge
3. 최종 배포 시 master와 dev 브랜치 merge

## commit convention
### 메시지
_만약 상세 내용 및 이슈넘버가 필요 없을 경우, git commit -m 명령어로 커밋 메시지 작성 가능_
```
타입: 제목
- 상세 내용 1
- 상세 내용 2
Resolves: #issueNo(해결한 이슈, 생략 가능)
See also: #issueNo(참고 이슈, 생략 가능)
```
---
### 타입
- Feat : 기능 구현
- Refactor : 리팩토링
- Fix : 버그 수정
- Docs : 문서 편집 (readme 등)
- Style : 코드 스타일 수정 (로직 변경은 없고 줄바꿈, 탭 등 형식만 수정할 경우)
- Test : 테스트 코드 작성, 수정
- Chore : 환경설정, 수정 (package.json, yarn lock ,next.config.js, .eslint.json 등 수정 시)
- Design : 스타일링 관련 변경 사항 (scss)