# Github Action으로 ec2 자동배포하기

## 목차




### 준비물
- GitHub Action
  - .github/workflows/*.yml 워크플로우 스크립트
- CodeDeploy가 실행할 스크립트
  - appspec.yml
  - appspec에서 사용하는 내부 hook
- AWS IAM
  - ec2 역할
  - codedeploy 역할
- ec2 
  - AWS Cli configure
  - AWS Codedeploy 설치
- S3
- AWS CodeDeploy
###
### 에러
- nvm이슈