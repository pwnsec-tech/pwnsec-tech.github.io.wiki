# 글 작성 참고


## 기본 규칙
기본적으로 글 상단에 아래 정보를 추가합니다.
```yaml
---
title: TITLE
date: YYYY-MM-DD HH:MM:SS +/-TTTT
categories: [TOP_CATEGORIE, SUB_CATEGORIE]
tags: [TAG]     # TAG names should always be lowercase
---
```
+ title : 글 제목
+ date : 글 작성 일시, e.g. 1999-12-31 23:59:59 +0900
+ categories : 글 카테고리, e.g. [Pwnable, Linux Kernel Exploit]
+ tags: 글 태그, e.g. [pwnable, exploit]

## 이미지 규칙
포스팅할 글에 이미지를 추가할 경우 다음 규칙을 따릅니다.
+ path to image (.png)
  + assets/post/`{top-categori-name}`/`{post-title-name}`/`{image-name}.png`
+ import image
  ```markdown
  ![img-description](/path/to/image)
  _Image Caption_
  ```


