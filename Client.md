# Client

```py
class Search(client_id : str = None, client_secret : str = None)
```
NaipyRequest를 감싸는 비동기 클라이언트 클래스 입니다.

***

```py
image(text : str) -> naipy.model.ImageNaipy
```
이미지를 검색합니다.
> **Parameters:  text(str)** - `text`와 관련된 이미지를 반환합니다.<br>
> **Returns:**  이미지의 정보를 담고 있는 **ImageNaipy**클래스를 반환합니다.<br>
> **Return type**: **ImageNaipy**<br>

```py
blog(text : str) -> naipy.model.BlogNaipy
```
블로그를 검색합니다.
> **Parameters:  text(str)** - `text`와 관련된 블로그를 반환합니다.<br>
> **Returns:**  블로그의 정보를 담고 있는 **BlogNaipy**클래스를 반환합니다.<br>
> **Return type**: **BlogNaipy**<br>

```py
book(text : str) -> naipy.model.BookNaipy
```
도서를 검색합니다.
> **Parameters:  text(str)** - `text`와 관련된 도서를 반환합니다.
> **Returns:**  도서의 정보를 담고 있는 **BookNaipy**클래스를 반환합니다.
> **Return type**: **BookNaipy**

