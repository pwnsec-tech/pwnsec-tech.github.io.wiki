# 글 작성 참고

## 1. 기본 규칙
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


## 2. 이미지 규칙
포스팅할 글에 이미지를 추가할 경우 다음 규칙을 따릅니다.
+ path to image (.png)
  + assets/post/`{top-categori-name}`/`{post-title-name}`/`{image-name}.png`
+ import image
  ```markdown
  ![img-description](/path/to/image)
  _Image Caption_
  ```
+ [참고 링크](https://github.com/cotes2020/jekyll-theme-chirpy/blob/master/_posts/2019-08-08-write-a-new-post.md)

## 3. ETC
### 3.1 Lists
#### Ordered list

1. Firstly
2. Secondly
3. Thirdly

#### Unordered list

- Chapter
  + Section
    * Paragraph

#### ToDo list

- [ ] Job
  + [x] Step 1
  + [x] Step 2
  + [ ] Step 3

#### Description list

Sun
: the star around which the earth orbits

### 3.2 Block Quote 
인용구 사용 방법

e.g.
> This line shows the _block quote_.

```.md
> This line shows the _block quote_.
```

### 3.3 Prompts 
프롬프트 사용 방법

```
> An example showing the `tip` type prompt.
{: .prompt-tip }

> An example showing the `info` type prompt.
{: .prompt-info }

> An example showing the `warning` type prompt.
{: .prompt-warning }

> An example showing the `danger` type prompt.
{: .prompt-danger }
```

### 3.4 Tables
테이블 생성 방법

e.g.
| Company                      | Contact          | Country |
|:-----------------------------|:-----------------|--------:|
| Alfreds Futterkiste          | Maria Anders     | Germany |
| Island Trading               | Helen Bennett    | UK      |
| Magazzini Alimentari Riuniti | Giovanni Rovelli | Italy   |
```
| Company                      | Contact          | Country |
|:-----------------------------|:-----------------|--------:|
| Alfreds Futterkiste          | Maria Anders     | Germany |
| Island Trading               | Helen Bennett    | UK      |
| Magazzini Alimentari Riuniti | Giovanni Rovelli | Italy   |
```

### 3.5 Links
<http://127.0.0.1:4000>
```
<http://127.0.0.1:4000>
```

### 3.6 Footnote (각주)
```
Click the hook will locate the footnote[^footnote], and here is another footnote[^fn-nth-2].

글 하단에 아래 코드 (reverse footnote) 추가
[^footnote]: The footnote source
[^fn-nth-2]: The 2nd footnote source
```
+ [^footnote] 가 윗 첨자로 변경되어 클릭하면 하단에 reverse footnote 로 focusing 됨

### 3.7 Inline Code
인라인 코드 사용 방법

e.g.
This is an example of `Inline Code`.
```
This is an example of `Inline Code`.
```

### 3.8 Code blocks
코드 블록 사용 방법
### Common

```
This is a common code snippet, without syntax highlight and line number.
```

### Specific Language
코드 블록 처음 부분에 언어 유형을 넣어준다. (모르면은 edit 눌러서 보셈 ㅋ)
```bash
if [ $? -ne 0 ]; then
  echo "The command was not successful.";
  #do the needful / exit
fi;
```
### 3.9 Mermaid SVG
Mermaid 를 사용하면 다양한 다이어그램을 그려줄 수 있다. [참고 링크](https://mermaid.js.org/syntax/flowchart.html)
```mermaid
 gantt
  title  Adding GANTT diagram functionality to mermaid
  apple :a, 2017-07-20, 1w
  banana :crit, b, 2017-07-23, 1d
  cherry :active, c, after b a, 1d
```

### 3.10 Video
영상을 임베딩시키는 방법
```
{% include embed/youtube.html id='Balreaj8Yqs' %}
```




