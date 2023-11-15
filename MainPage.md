# 디자인

## 모바일

![localhost_3000_(Mobile) (1)](https://github.com/codeit-part2-team4/rolling/assets/117700203/b6b52ce3-2c96-4530-aa88-9626233c7c20)


## 태블릿

![localhost_3000_(Tablet)](https://github.com/codeit-part2-team4/rolling/assets/117700203/3bff85ac-ff8e-4fc6-8048-55a99fbcd128)


## PC

![localhost_3000_(PC) (1)](https://github.com/codeit-part2-team4/rolling/assets/117700203/150ef192-e1d8-467e-9c6b-6e0466a07664)

# 실제 구현 코드
```jsx
function MainPage() {
  const navigate = useNavigate();

  function handleMovetoListClick(e) {
    e.preventDefault();
    navigate("/list");
  }

  return (
    <>
      <Helmet>
        <title>Rolling</title>
      </Helmet>
      <NavBar />
      <S.MainPageDiv>
        <S.Section>
          <S.DescriptionDiv>
            <S.PointDiv>Point. 01</S.PointDiv>
            <S.MainH1>
              누구나 손쉽게, 온라인
              <S.BrTag /> 롤링 페이퍼를 만들 수 있어요
            </S.MainH1>
            <S.MainH2>로그인 없이 자유롭게 만들어요.</S.MainH2>
          </S.DescriptionDiv>
          <S.ImgContainer>
            <S.ImgBox>
              <S.SingleImg src={Card1} alt="카드1이미지" />
              <S.SingleImg src={Card2} alt="카드2이미지" />
              <S.SingleImg src={Card3} alt="카드3이미지" />
            </S.ImgBox>
          </S.ImgContainer>
        </S.Section>
        <S.Section flexdirection="row-reverse">
          <S.DescriptionDiv>
            <S.PointDiv>Point. 02</S.PointDiv>
            <S.MainH1>
              서로에게 이모지로 감정을
              <S.BrTag /> 표현해보세요
            </S.MainH1>
            <S.MainH2>롤링 페이퍼에 이모지를 추가할 수 있어요.</S.MainH2>
          </S.DescriptionDiv>
          <S.ImgContainer>
            <S.EmojiImg src={Emoji} alt="이모지이미지" />
          </S.ImgContainer>
        </S.Section>
        <S.ButtonContainer>
          <Button size="full" onClick={(e) => handleMovetoListClick(e)}>
            구경해보기
          </Button>
        </S.ButtonContainer>
      </S.MainPageDiv>
    </>
  );
}
```

# 설명