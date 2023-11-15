# 디자인

## 모바일

![localhost_3000_(Mobile) (2)](https://github.com/codeit-part2-team4/rolling/assets/117700203/02a7515b-77f0-4af4-8187-0a99d5c5a5c5)

## 태블릿

![localhost_3000_(Tablet) (1)](https://github.com/codeit-part2-team4/rolling/assets/117700203/f1534e79-1cee-426e-8ccc-39d77e4e0b35)

## PC

![localhost_3000_(PC) (2)](https://github.com/codeit-part2-team4/rolling/assets/117700203/b3b07827-743c-4671-8913-ce49477d8acf)

# 실제 구현 코드
```jsx
function PaperListPage() {
  const { data: recentPaper } = useRequest({
    options: {
      url: "recipients/",
      method: "get",
    },
  });

  const { data: popularPaper } = useRequest({
    options: {
      url: "recipients/",
      method: "get",
      params: {
        sort: "like",
      },
    },
  });

  return (
    <>
      <Helmet>
        <title>롤링 페이퍼 목록 - Rolling</title>
      </Helmet>
      <NavBar />
      <S.Container>
        <PaperSection title="인기 롤링 페이퍼 🔥" papers={popularPaper} />
        <PaperSection title="최근에 만든 롤링 페이퍼⭐️" papers={recentPaper} />
      </S.Container>
      <S.ButtonContainer>
        <Link to="/post">
          <S.StyledButton size="lg">나도 만들어보기</S.StyledButton>
        </Link>
      </S.ButtonContainer>
    </>
  );
}

function PaperSection({ title, papers }) {
  const [slideIndex, setSlideIndex] = useState(0);

  const slideLeft = () => {
    if (slideIndex <= 0) return;
    setSlideIndex((prev) => prev - 1);
  };
  const slideRight = () => {
    if (slideIndex - 1 >= papers?.results?.length - 4) return;
    setSlideIndex((prev) => prev + 1);
  };

  return (
    <S.Section>
      <S.Title>{title}</S.Title>
      <S.CardContainer>
        {papers ? (
          papers?.results?.map((paper) => (
            <Link key={paper?.id} to={`/post/${paper?.id}`}>
              <PaperCard data={paper} slideIndex={slideIndex} />
            </Link>
          ))
        ) : (
          <Fallback />
        )}
        {slideIndex > 0 && (
          <S.ArrowButtonContainer $left>
            <Button.Arrow type="button" left onClick={slideLeft} />
          </S.ArrowButtonContainer>
        )}
        {slideIndex < papers?.results?.length - 4 && (
          <S.ArrowButtonContainer $right>
            <Button.Arrow type="button" right onClick={slideRight} />
          </S.ArrowButtonContainer>
        )}
      </S.CardContainer>
    </S.Section>
  );
}

function Fallback() {
  return (
    <S.FallbackContainer>
      <S.Loading src={Loading} />
    </S.FallbackContainer>
  );
}
```

# 설명