# CodeSpace 핵심 기능 설명

## 👨‍🚀 코드 블럭
<div>
<div align="center" >
  <img src="https://github.com/FRONTENDSCHOOL5/final-03-code-space/assets/75787973/f66b89e8-c1b7-4ce0-aca0-7a6cecc69907" alt="코드 블럭" align="center" width="300px" height="700px">
</div>
<br/>
  <pre>

```jsx
import { Prism as SyntaxHighlighter } from "react-syntax-highlighter";

<SyntaxHighlighter language={language} style={atomDark}>
  {code}
</SyntaxHighlighter>;
```
</pre>
</div>

## 👨‍🚀 검색어 저장
<div>
<div align="center" >
  <img src="https://github.com/FRONTENDSCHOOL5/final-03-code-space/assets/102468625/3dec55a8-d5c0-41e0-9892-3540e0d00f22" alt="코드 블럭" align="center" width="300px" height="700px">
</div>
<br/>
  <pre>

```jsx
  const [searchParams, setSearchParams] = useSearchParams();

  const handleSearch = event => {
    const searchContent = event.target.value;
    setSearchContent(searchContent);
    if (searchContent !== '' || !searchTabToggle) {
      setResetToggle(true);
    }
    
    const regex = new RegExp(searchContent, 'gi');
    const results = feedList.filter(
      post => regex.test(post.title) || regex.test(post.contents) || regex.test(post.code),
    );
    setSearchResults(results);

    setSearchParams({ query: searchContent });
  };

  useEffect(() => {
    const query = searchParams.get('query');

    if (query) {
      setSearchContent(query);
      const regex = new RegExp(query, 'gi');
      const results = feedList.filter(
        post => regex.test(post.title) || regex.test(post.contents) || regex.test(post.code),
      );
      setSearchResults(results);
    }
  }, [feedList, searchParams]);
```
</pre>
</div>

## 👨‍🚀 댓글 작성 시간
<div>
<div align="center" >
  <img src="https://github.com/FRONTENDSCHOOL5/final-03-code-space/assets/75787973/57fac784-08aa-4490-9382-d9df94cf5f3f" alt="코드 블럭" width="300px" height="700px">
</div>
  <pre>

   ```jsx
function elapsedTime(date) {
  const start = new Date(date);
  const end = new Date();

  const diff = (end - start) / 1000;

  const times = [
    { name: '년', milliSeconds: 60 * 60 * 24 * 365 },
    { name: '개월', milliSeconds: 60 * 60 * 24 * 30 },
    { name: '일', milliSeconds: 60 * 60 * 24 },
    { name: '시간', milliSeconds: 60 * 60 },
    { name: '분', milliSeconds: 60 },
  ];

  for (const value of times) {
    const betweenTime = Math.floor(diff / value.milliSeconds);

    if (betweenTime > 0) {
      return `${betweenTime}${value.name} 전`;
    }
  }
  return '방금 전';
}

export default elapsedTime;
```
  </pre>
</div>


## 👨‍🚀 필터링 기능
<div>
<div align="center" >
  <img src="https://github.com/FRONTENDSCHOOL5/final-03-code-space/assets/75787973/3d999b24-207e-4bbe-9d19-8ae93f8600a8" alt="코드 블럭" width="300px" height="700px">
  <img src="https://github.com/FRONTENDSCHOOL5/final-03-code-space/assets/102468625/942fefa2-f27a-4273-9748-c302134a2dc0" alt="코드 블럭" width="300px" height="700px">
</div>
  <pre>

   ```jsx
//extractstring 함수
// 제목, 본문 찾기 함수
//content : 
//"\\\"title:이거 처음 써보는데\\\"\\\"category:자유게시판\\\"\\\"code:let me = \"pig\"\nconsole.log(\"me = \"+ //me)\\\"\\\"content:여기서 코드 작성도 되네요? 우왕\\\"\\\"language:javascript\\\""

export function extractString(inputString, extractType) {
  if (inputString === undefined) {
    return null;
  }
  const startIndex = inputString.indexOf(`\\"${extractType}:`);
  if (startIndex === -1) {
    return null; // 해당 타입의 문자열이 없으면 null 반환
  }

  const endIndex = inputString.indexOf('\\"', startIndex + extractType.length + 3);
  if (endIndex === -1) {
    return null; // \\" 다음에 \\" 문자열이 없으면 null 반환
  }

  const extractedString = inputString.substring(startIndex + extractType.length + 3, endIndex);
  const remainingString = inputString.substring(endIndex + 2);
  return {
    extracted: extractedString,
    remaining: remainingString,
  };
}

```

<br/>

```jsx
//사용코드
{(tagState === '전체' ? FeedList : tagState === '팔로잉' ? followingFeed : allFeed).map(item => {
  const extractedData = extractString(item.content, 'title');
  if (extractedData === null) {
    return null;
  }
  const { extracted, remaining } = extractedD
  const categoryData = extractString(remaining, 'category');
  if (categoryData === null) {
    return null;
  }
  const category = categoryData.extrac
  const codeData = extractString(categoryData.remaining, 'code');
  if (codeData === null) {
    return null;
  }
  const contentData = extractString(codeData.remaining, 'content');
  if (contentData === null) {
    return null;
  }
  const languageData = extractString(contentData.remaining, 'language');
  if (languageData === null) {
    return null;
  }
  
  if (tagState !== '전체' && tagState !== '팔로잉' && tagState !== category) {
    return null;
  }

  const title = extracted;
  const content = contentData.extracted;
  const language = languageData.extracted;
  const code = formatCodeSnippet(codeData.extracted);


```
  </pre>
</div>

<details>
<summary>진짜 핵심기능</summary>
<div markdown="1">

## 👨‍🚀 우주인 
<div>
<div align="center" >
  <img src="https://github.com/FRONTENDSCHOOL5/final-03-code-space/assets/75787973/82d98f83-1cc5-4617-a725-2d3b7f4c25bb" alt="코드 블럭" align="left" width="500px" height="700px">
</div>
</div>
</details>
</div>

