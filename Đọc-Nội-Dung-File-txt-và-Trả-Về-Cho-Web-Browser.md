# Đọc nội dung của 1 file txt sau đó trả về hiển thị lên trình duyệt web
* Tham khảo : https://techblog.vn/golang-writing-web-applications
```
package main

import (
	"fmt"
	"io/ioutil"
	"net/http"
)

type Page struct {
	Title string
	Body  []byte
}

//Tạo một function có tên là save, là thuộc tính của con trỏ Page,
//không có parameters và giá trị trả về có type là error.
//parameter thứ 3 của function WriteFile là một số nguyên 0600. Đây cũng là permissions khi tạo file.
func (p *Page) save() error {
	filename := p.Title + ".txt"
	return ioutil.WriteFile(filename, p.Body, 0600)
}

func loadPage(title string) (*Page, error) {
	filename := title + ".txt"
	body, err := ioutil.ReadFile(filename)
	if err != nil {
		return nil, err
	}

	return &Page{Title: title, Body: body}, nil

}

func viewHandler(w http.ResponseWriter, r *http.Request) {
	title := r.URL.Path[len("/view/"):]
	p, _ := loadPage(title)
	fmt.Fprintf(w, "<h1>%s</h1><div>%s</div>", p.Title, p.Body)
}

func main() {
	http.HandleFunc("/view/", viewHandler)
	http.ListenAndServe(":8080", nil)
}

```