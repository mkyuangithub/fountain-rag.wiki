# Quick Start
## Before start

before start please make sure the SECRET_KEY should be same in Vue project: fountain-web and Spring Boot projects.

In vue the SECRET KEY is configured here:
![图片](https://github.com/user-attachments/assets/45320347-79e6-4268-8d41-824745723952)

And in spring boot the SECRET KEY is configured here in the nacos->local namespace->common.yaml:

![图片](https://github.com/user-attachments/assets/6c44186a-fc10-4829-918d-28e1f3e65e2f)
![图片](https://github.com/user-attachments/assets/56e36971-adee-42b7-b248-d66bdd284545)

**Please make sure the SECRET KEY must be in 16 words length and mixed with Alpha & Number, because we use the PBEWithAES to encrypt and decrypt.**

## How to start the code in your Dev Environment
Assume you are using the intellij:  
![](https://github.com/mkyuangithub/fountain-rag/blob/main/img/wiki/1.jpg)
![图片](https://github.com/user-attachments/assets/41f715ed-e86c-4b95-9912-3ab72b2b6da8)

**The start command is as following shows:  **
`-Xms512m -Xmx512m -Dspring.cloud.bootstrap.location=D:/fountain-space/fountain/fountainbase/conf/bootstrap-local.yml`

You should start the both of 2 projects:
* fountaingateway
* fountainbase