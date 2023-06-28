# CodeSpace 핵심 기능 설명

## 👨‍🚀 코드 블럭
<div>
  <img src="https://github.com/FRONTENDSCHOOL5/final-03-code-space/assets/75787973/f66b89e8-c1b7-4ce0-aca0-7a6cecc69907" alt="코드 블럭" align="left" width="300px" height="700px">
  <pre>
    <code>
      const URL = 'https://api.mandarin.weniv.co.kr';
      const reqPath = `/profile/${accountName}/follower?limit=100`;

      async function getFollowData() {
        try {
          const response = await axios.get(URL + reqPath, {
            method: 'get',
            headers: {
              // 프로필 정보 요청 (토큰 필요)
              Authorization: `Bearer ${token}`,
              'Content-type': 'application/json',
            },
          });

          setFollowList(response.data);
        } catch (error) {}
      }

      return (
        <>
          <MainHeader type="profile" />
          <SFollowerList>
            {followList.map(follow => {
              return <FollowListCard key={follow._id} profile={follow} />;
            })}
          </SFollowerList>
          <BottomNav />
        </>
      );

      const SFollowerList = styled.div`
        padding: 20px 16px;
        color: var(--white);
        font-family: var(--default-font);
      `;
    </code>
  </pre>
</div>

## 👨‍🚀 댓글 작성 시간
<div>
  <img src="https://github.com/FRONTENDSCHOOL5/final-03-code-space/assets/75787973/57fac784-08aa-4490-9382-d9df94cf5f3f" alt="코드 블럭" align="left" width="300px" height="700px">
  <pre>
    <code>
      const URL = 'https://api.mandarin.weniv.co.kr';
      const reqPath = `/profile/${accountName}/follower?limit=100`;

      async function getFollowData() {
        try {
          const response = await axios.get(URL + reqPath, {
            method: 'get',
            headers: {
              // 프로필 정보 요청 (토큰 필요)
              Authorization: `Bearer ${token}`,
              'Content-type': 'application/json',
            },
          });

          setFollowList(response.data);
        } catch (error) {}
      }

      return (
        <>
          <MainHeader type="profile" />
          <SFollowerList>
            {followList.map(follow => {
              return <FollowListCard key={follow._id} profile={follow} />;
            })}
          </SFollowerList>
          <BottomNav />
        </>
      );

      const SFollowerList = styled.div`
        padding: 20px 16px;
        color: var(--white);
        font-family: var(--default-font);
      `;
    </code>
  </pre>
</div>


## 👨‍🚀 팔로잉 탭
<div>
  <img src="https://github.com/FRONTENDSCHOOL5/final-03-code-space/assets/75787973/3d999b24-207e-4bbe-9d19-8ae93f8600a8" alt="코드 블럭" align="left" width="300px" height="700px">
  <pre>
    <code>
      const URL = 'https://api.mandarin.weniv.co.kr';
      const reqPath = `/profile/${accountName}/follower?limit=100`;

      async function getFollowData() {
        try {
          const response = await axios.get(URL + reqPath, {
            method: 'get',
            headers: {
              // 프로필 정보 요청 (토큰 필요)
              Authorization: `Bearer ${token}`,
              'Content-type': 'application/json',
            },
          });

          setFollowList(response.data);
        } catch (error) {}
      }

      return (
        <>
          <MainHeader type="profile" />
          <SFollowerList>
            {followList.map(follow => {
              return <FollowListCard key={follow._id} profile={follow} />;
            })}
          </SFollowerList>
          <BottomNav />
        </>
      );

      const SFollowerList = styled.div`
        padding: 20px 16px;
        color: var(--white);
        font-family: var(--default-font);
      `;
    </code>
  </pre>
</div>


## 👨‍🚀 우주인 
<div>
  <img src="https://github.com/FRONTENDSCHOOL5/final-03-code-space/assets/75787973/82d98f83-1cc5-4617-a725-2d3b7f4c25bb" alt="코드 블럭" align="left" width="300px" height="700px">
  <pre>
    <code>
      const URL = 'https://api.mandarin.weniv.co.kr';
      const reqPath = `/profile/${accountName}/follower?limit=100`;

      async function getFollowData() {
        try {
          const response = await axios.get(URL + reqPath, {
            method: 'get',
            headers: {
              // 프로필 정보 요청 (토큰 필요)
              Authorization: `Bearer ${token}`,
              'Content-type': 'application/json',
            },
          });

          setFollowList(response.data);
        } catch (error) {}
      }

      return (
        <>
          <MainHeader type="profile" />
          <SFollowerList>
            {followList.map(follow => {
              return <FollowListCard key={follow._id} profile={follow} />;
            })}
          </SFollowerList>
          <BottomNav />
        </>
      );

      const SFollowerList = styled.div`
        padding: 20px 16px;
        color: var(--white);
        font-family: var(--default-font);
      `;
    </code>
  </pre>
</div>

