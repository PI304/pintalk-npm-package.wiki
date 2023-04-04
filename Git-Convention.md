## branch strategy
Lightweight Branching Model

Feature Branch

새로운 기능을 추가하는 경우, Feature/[기능이름] 의 형태로 main 브랜치에서 분기합니다.

기능의 단위가 크거나 같은 기능을 여러 단위로 쪼개는 경우 기능 이름 뒤에 순차적으로 넘버를 붙이도록 합니다.

Fix Branch

기존 기능을 수정할 경우, Fix/[수정한 기능이름] 의 형태로 main 브랜치에서 분기합니다.

## Commit Convention

feat: 기능 추가인 경우

fix: 기존 코드를 수정하는 경우

design: UI만 수정하는 경우

refac: 기존 코드를 (기능변경 없이) 리팩토링하는 경우

test: 테스트 코드를 추가하는 경우

build : 테스트를 위해 빌드하여 dist 파일만 수정되는 경우

style: 공란, 빈 줄 제거 등 단순히 코드가 보여지는 방식만 수정하는 경우

comment: 주석만 변경/추가/제거한 경우