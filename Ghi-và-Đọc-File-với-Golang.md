# Ghi và đọc file trong golang
* Tham khảo: https://techblog.vn/golang-writing-web-applications
```
package main

import (
	"fmt"
	"io/ioutil"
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
func main() {

	p1 := &Page{Title: "TestPage", Body: []byte("This is sample page")}
	p1.save()
	p2, _ := loadPage("TestPage")
	fmt.Println(string(p2.Body))
}

```