# Empty interface : interface{}
* Ngoài interface có chứa khai báo hàm, interface còn một khái niệm là empty interface, hay interface{}. Interface này không có hàm, cũng có nghĩa là tất cả các loại variables hay struct… đều có thể thoả mãn làm param cho hàm nhận vào empty interface.
```
func DoSomething(v interface{}) {
   // ...
}
//Hàm này nhận vào bất cứ loại param nào.
```
* Như vậy ta có thể sử dụng empty interface cho các hàm nào mà param truyền vào vẫn chưa xác định cụ thể. Khi vào trong hàm thì tuỳ trường hợp sẽ có các cách tuỳ biến để convert về giá trị chúng ta cần.
* Ví dụ, ta có hàm PrintAll nhận vào một mảng giá trị empty interface.
```
func PrintAll(vals []interface{}) {
    for _, val := range vals {
        fmt.Println(val)
    }
}
```
* Trong hàm main ta tiến hành convert:
```
func main() {
    names := []string{"stanley", "david", "oscar"}
    vals := make([]interface{}, len(names))
    for i, v := range names {
        vals[i] = v
    }
    PrintAll(vals)
}

```