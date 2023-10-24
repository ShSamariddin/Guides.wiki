## # Lecture 1
***
## Declaration
Существует несколько способа объявить переменную
### var
>```Go
>var a, b = 1, 2
>```
>Нельзя объявлять переменную повторно внутри одной функции
>```Go
>var a, b = 1, 2
>var a, c = 2, 3 // a redeclared in this block
>```
### :=
>```Go
>a, b := 1, 2
>```
> В этом случай можно объявлять повторно 
>```Go
>a, b := 1, 2
>a, c := 1, 2
>```
> Но одна переменная хотя бы должна объявляться. 
>```Go
>a, b := 1, 2
>a, b := 1, 2 //no new variables on left side of :=
>```
### new
>```Go
> t := new(int)
>```
> new создает переменную с указанным типом и возвращает ссылку на нее
## pointers
указатели в go работают почти также как и в плюсах
>```Go
>x := 1
>p := &x
>//можно поменять значения в x
>*p = 2 // x = 2
>```
в отличие от плюсов в go можно возвращать ссылку на локальную переменную в функции
>```Go
>func f() *int{
>     v := 1
>     return &v
>}
>p := f() //p = 1
>```
## Flags
Аргументы бывают двух видов именованный и неименованный 
### Неименованный
* Неименованный аргумент задаются как обычный аргумент, они идут подряд в командной строке 
* Если запустить данную программу с неименованными аргументами, то они будут храниться в ```flag.Args()``` как массив в исходном порядке.
 
 go run main.go 1 2 3 
```Go
import (
	"flag"
       "fmt"
)
 func main() {
	flag.Parse()
	fmt.Println(strings.Join(flag.Args(), *sep)) //1 2 3
}
```
### Именованный 
 Именованный аргумент задаются следующим образом 
 
 go run main.go -consoleName=samtry
```Go
 import (
	"flag"
	"fmt"
)

var (
	sign = flag.String("consoleName", "default is nothing", "group of people name")
)

func main() {
	flag.Parse()
	fmt.Println(*sign)
}
## type declaration
Можно задать новый тип на основе существующего для того, чтобы избежать ошибок при сравнении двух одинаковых типов, но относящихся к разным сущностям. Например, если у нас есть рост и вес, которые измеряются в float, мы можем их сравнить в коде, но логически это две разные сущности. Для таких случаев мы можем воспользоваться type, чтобы их нельзя было сравнить.
```Go
type OldType int
type NewType int
func main() {
	var a OldType = 2
	var b NewType = 2
	if a == b { //Error: invalid operation: a == b (mismatched types OldType and NewType) 
		print("samtry")
	}
        //мы можем сделать cast, чтобы можно было сравнить
        var c NewType = NewType(a)
        if b == c { //it's ok
		print("samtry")
	}
}
```
## package initialization 
### Глобальный переменные
Глобальный переменные можно задавать в любом порядке
>```Go
>var a = 1
>var b = a + c 
>var c = 1
>```
Вышеупомянутый пример работает корректно
### init
Так же есть функции init(), который выполняется на этапе компиляции. Это нужно для того, чтобы инициализировать массив
>```Go
>var b = 0
>func init() {
>	b = 5 // выполнится на этапе компиляции
>}
>func main() {
>	fmt.Printf("%d", b)// 5
>}
>```
## strings
strigns - неизменная последовательность байт
s[i] -  обращается к i-тому байту(не символу)
### initialization 
Строку можно указать двумя способами 
1. "hello"
> в этом случай можно указать просто строку. Работает как в c++
2. ``
>в этом случай можно написать длинную строку не указав \n
>```Go
>str := `samtry
>this`
>fmt.Printf("%s", str)//"samtry\nthis"
>```
### size
* len()
Возвращает количетво байтов в строке
* RuneCountInString
Возвращает количество символов
### convert
* []rune - это метод конвертации строки в массив символов
>```Go
>str := "samtry"
>chStr := []rune(str) //каждый символ будет занимать 32 бита
>```
>Это нужно для конвертации строки, который содержит не ASCII символ
* []byte
>```
>str := "samtry"
>chStr := []byte(str) //каждый символ будет занимать 8 бит
>```
> Это нужно для конвертации строки, который содержит только ASCII символ
### Buffer
buffer работает быстрее конкатенации  
> ```Go
> func intsToString(values []int) string{
>   var buf bytes.Buffer
>   buf.WriteByte('[')
>   for i, v :=. range values {
>     if i > 0 {
>       buf.WriteString(", ") //записать строку
>     }
>     fmt.Fprintf(&buf, "%d", v)//можно записать не в консоль а внутри buf
>   }
>   buf.WriteByte(']')
>   return buf.String()
> }
> ```
## Constants
### const
> ```Go
> const (
>     a = 1
>     b// из-за отсутствие инициализаций b копирует значения a себе b = 1
>     c = 2
>     d// аналогично как и в случай с d = 2
> )
> ```
fmt.Println(a, b, c, d) // 1, 1, 2, 2
### iota
Есть константа iota, которая работает следующим образом: после каждого ее применения внутри одного блока значение этой константы увеличивается на 1.
> ```Go
> const (
>     a = iota // a = 0
>     b //Здесь b = iota, так как iota была применена ранее, и ее значение увеличивается на 1 следовательно b = 2.
>     c // c = 3
> )
> type pow int
> const (
>     p0 pow =(1 << iota) // a = 1
>     b //b = 2
>     c // c = 4
> )
> ```
### untyped constant
Такие константы имеют преимущество в том, что они могут быть очень большими (до 256 бит).
> ```Go
> const (
>  _ = 1 << (10 * iota)
>  KB
>  MB
>  GB
>  TB
>  PB
> )
> ```
Это будет работать нормально, поскольку у нас есть ограничение в 256 бит для сравнений, а тип данных int занимает только 32 бита.
## Arrays
Есть 5 разных способа задать массив
> ```Go
> //По дефолту значения массива равны нулю
> var a [3]int//{0, 0, 0)
> var q = [3]int{1, 2, 3} //{1, 2, 3}
> var r = [3]int{1, 2} //{1, 2, 0}
> var d = [...]int{1, 2, 3} //{1, 2, 3}
> var h = [...]int[1:-1, 3:2, 5: 4}//{-1, 0, 3, 0, 4}
> ``` 
## Slices
### Объявление
Здесь логика аналогична логике для вектора в языке C++
> ```Go
> mySlice := make([]int, len, cap)// len -это длина,  cap - капасити
> ```
Когда мы создаем slice  таким образом у нас создаются cap  неявных элемента и len из них доступны нам.
### print slice
> ```Go
> for i := 0; i < len(mySlice); i++ {
>     fmt.Printf("%d ", mySlice[i])
> }
> ```
### функции
* Длину и капасти можно узнать следующим образом
> ```Go
> len(mySlice)// длина
> cap(mySlice)//капасити
> ```
* срез указывает на главный слайс и если в каком-то из них поменять какой-то элемент то они все поменяются 
> ```Go
> mySlice := make([]int, 2, 3)
> part1 := mySlice[:1]
> part1[0] = 1
> part1 = append(part1, 2)
> part2 := mySlice[:2]
> //print part1 -> 1, 2
> //print part2 -> 1, 2
> ```
* Так же есть функция append
> ```Go
> mySlice := make([]int, 2, 3)
> //print mySlice -> 0, 0
> //cap: 3, len: 2 
> mySlice = append(mySlice, 3, 4, 5)
> //cap: 6, len 5 когда капастит заканчивается slice автоматический копируется в новый с увеличенным капасити в два раза  
> //print mySlice -> 0 0 3 4 5
> mySecondSlice := make([]int, 0, 3)
> mySecondSlice = append(mySecondSlice, 6, 7, 8)
> mySlice = append(mySlice, mySecondSlice...)
> ```
* delete
> ```Go
> // i = 2
> //mySlice = 1 2 3 4 5 6
> //mySlice[i:] = 3 4 5 6
> // mySlice[i + 1:] = 4 5 6
> //Когда мы выполняем операцию copy, мы фактически заменяем элементы с позиции i до конца на элементы с позиции i+1 до конца.
> //То есть результатом будет последовательность 1, 2, 4, 5, 6, 6. Затем нам нужно удалить последний элемент.
> copy(mySlice[i:], mySlice[i + 1:])
> mySlice = mySlice[:len(mySlice) - 1]
> ```
## Map
### Объявление
> ```Go
> ages := make(map[string]int)
> ages["sam"] = 31
> ages["try"] = 34
> ```
или 
> ```Go
> ages := map[string]int{
>     "sam": 31
>     "try": 34
> }
> ```
### Update
> ```Go
> ages["sam"] += 1//32
> ages["sam"] ++//33
> _ = &ages["bob"] /нельзя брать ссылку
> ```
### Проверка ключа
> ```Go
> age, ok := ages["samar"]
> if !ok {
> //samar is not a key
> }
> ```
or
> ```Go
> if age, ok := ages["sam"]; !ok {}
> ```
### delete
1.
> ```Go
> delete(ages, "key")
> ```
2. утверждается, что такое удаление работает за o(1) 
> ```Go
> for key := range ages {
>    delete(ages, key)
> }
> ```
### loop
> ```Go
> for key, val := range ages {
>    fmt.Printf("name: %s, value: %d\n", key, val)
> }
> ```
## Set
Сет как таковой нет в golang, но можно использовать map
> ```Go
>     mySet := make(map[string]interface{})
>
>     // Добавляем элементы в множество
>     mySet["banana"] = nil
>
>     // Проверяем наличие элемента в множестве
>     if _, ok := mySet["banana"]; ok {
>         fmt.Println("Banana exists in the set")
>     }
>
> ```
## Struct
### Инициализация
> ```Go
> type Point struct {X, Y int}
> P := Point{1, 2} //можно но не приветсвуется
> P := Point{X: 1, Y: 2} //ok
> ```
### Сравнения структур
> ```Go
> type Point struct {X, Y int}
> P := Point{X: 1, Y: 2}
> q := Point{X: 1, Y: 2}
> (p.X == q.X and p.Y == q.Y) // True
> (p == q) // True
> ```
Однако в Go нельзя писать кастомные операторы ==, как это делается в C++.
### struct embedding 
Это способ использование одной структуры внутри другой
> ```Go
> type Sam struct{
>    A: int
> }
> type Try struct{
>    Sam
>    B: int
> }
> samtry := Try{
>     Sam: Sam{A: 2}
>     B: 3
> }
> fmt.Println(samtry.A)// 2
> fmt.Println(samtry.Sam.A)// 2
> ```
* Если есть пересечение полей между двумя структурами, и в структуре 'try' также существует поле с названием 'A', то нам пришлось бы обращаться к этому полю, указывая 'Sam'
* Но это не наследование, так как нельзя переопределять
## Json
> ```Go
> type Movie struct {
>    Title string
>    Year  int `json: "year"`
>    Color bool `json: "color, omitempty"`
>    Actors []string
> }
> ```

Параметры json нужен для сериализации и десериализации класса 
omitempty - ставиться тогда, когда мы не хотим конвертировать нулевое значение поля в json

### Marshal
> ```Go
> data, err = json.Marshal(movies)
> err = json.Unmarshal(data, &movies)
> ```

## Function
### обычная функция
> ```Go
> func name(parameter-list) (result-list) {
> }
> ```
можно сократить параметры
> ```Go
> func f(a, b, c int, s string) {
> }
> ```
### multiple return values
> ```Go
> func f() (int, int, int){
>     return 1, 2, 3
> }
> ```
### named return value
Можно написать имена возвращаемых значений, и затем внутри кода можно будет присвоить этим переменным значение, и нет необходимости использовать return
> ```Go
> func f() (name, surname string, age int){
>     age = 24
>     name, surname = "samar", "sharipov"
> }
> ```
### переменный число аргументов
> ```Go
> func sum(vals ...int) int {
>    total := 0
>    for _, val := range vals {
>      total += val
>    }
>    return total 
> }
> values := []int{1, 2, 3, 4}
> sum(valuees...)
> sum(0, values) //compilation error 
> ```
### функция как переменная 
> ```Go
> func add(a, b int) int {
> 	return a + b
> }
> var myFunc func(int, int) int // Объявляем переменную типа функции
> myFunc = add                  // Присваиваем функцию переменной
> result := myFunc(2, 3)        // Вызываем функцию через переменную
> fmt.Println(result)           // Вывод: 5
> ```
### функция как параметр функции
> ``` Go
> func myFunction(x int) int {
>     return x * 2
> }
> func processFunction(fn func(int) int, y int) int {
>     result := fn(y)
>     return result
> }

> result := processFunction(myFunction, 5)
> fmt.Println(result) // Вывод: 10
> ``` 
### функция внутри функции 
> ```Go
>
> func outerFunction() {
> 	outerVariable := "Я внешняя функция"
>
> 	// Вложенная функция
> 	innerFunction := func() {
> 		fmt.Println(outerVariable) // Имеет доступ к outerVariable
> 		fmt.Println("Я вложенная функция")
> 	}
>
> 	// Вызываем вложенную функцию
> 	innerFunction()
> }
> ```
## Errors 
Есть неявное соглашение в том, что если функция возвращает ошибку, то ошибка должна быть передана как последний возвращаемый аргумент в функции
> ```Go
> func f() (int, int, error){
> } 
> ```
### Wrapper
так же если у вас функции вызываються рекурсивно то каждая функция, который получает ошибку должен дополнить ее и передать выше, чтобы по ошибки легче было понятно стектрейс  
> ```Go
> doc, err := html.Parse(resp.Body)
> if err != nil {
>     return nil, fmt.Errorf("parsing %s as HTML: %w", url, err
> }
> ```
%w - это для ошибок
fmt.Errorf() - функция который дописывает ошибку и возвращает полученный результат
В этом примере мы дополнили функцию строкой из url, чтобы потом по ошибке понять какую ссылку мы не смогли распарсить

### io
> ```Go
>    r, _, err := in.ReadRune()
>    if err == io.EOF {
>      break // прочитали конец файла
>    }
> ```

### Is 
Как нам проверить на равенство ошибку?
> ```Go
> if err == os.ErrExist {}
> ```
Как мы поняли выше, у нас есть способ добавить разные сообщения к ошибке. Но что, если к нашей ошибке что-то еще было добавлено?
В таком случае, способ, описанный выше, может не сработать. 
Для таких сравнений есть Is, который внутри себя удалить все добавленные сообщения и проверить чистую ошибку

> ```Go
> if errors.Is(err, os.ErrExist) {}
> ```

### As
Так же как мы мы знаем ошибку можно обернуть в другую ошибку и тогда мы не сможем найти первоначальную ошибку. И для таких случаев у нас есть As
> ```Go
> if _, err := os.Open("non-existing"); err != nil {
> 	var pathError *fs.PathError
> 	if errors.As(err, &pathError) {
> 		fmt.Println("Failed at path:", pathError.Path)
> 	} else {
> 		fmt.Println(err)
> 	}
> }
> ```
## Methods

В языке Go нет такого понятия, как "this" или "self", как в некоторых других объектно-ориентированных языках программирования. Вместо этого в Go используется обычное именование для методов.

Чтобы определить метод для структуры (или типа), вы просто создаете функцию, указывая получателя (receiver) перед именем функции. Получатель - это параметр, который указывает на экземпляр структуры, для которого будет вызываться метод.

> ```Go
> type MyStruct struct {
>     Value int
> }
>
> // Метод для структуры MyStruct
> func (s MyStruct) MyMethod() {
>     fmt.Println("Значение:", s.Value)
> }
>
> // Если мы хотим работать с указателям нашего класса, чтобы менять его то в receiver наш класс указываем как указатель
> func (s *MyStruct) Square() int{
>     s.Value = s.Value * s.Value
>     return s.Value
> }
> s.MyMethod() //Значение: 2
> s.Square()
> s.MyMethod() //Значение: 4
> ```
можно так же создать новый тип и receiver применить к этому типу
> ```Go
> type StructList []MyStruct 
> func (s StructList) SquareSum() int{
> 	sum := 0
> 	for i := range s {
> 		sum += s[i].Square()
> 	}
> 	return sum
> }
>
> s := StructList{{Value: 2}, {Value: 3}}
> fmt.Println(s.SquareSum())
> ```
### Embedding receiver

> ```Go
> type MyStruct struct {
> 	Value int
> }
> 
> // Метод для структуры MyStruct
> func (a MyStruct) Sum(b MyStruct) {
> 	a.Value = a.Value + b.Value
> }
> 
> type EmbedStruct struct {
> 	MyStruct
> 	name string
> }
> x := MyStruct{Value: 2}
> y := MyStruct{Value: 3}
> x.Sum(y)
> fmt.Println(x.Value)//5
> a := EmbedStruct{MyStruct: MyStruct{Value: 2}, name: "sam"}
> b := EmbedStruct{MyStruct: MyStruct{Value: 5}, name: "sam"}
> 
> //Заметим что мы передали MyStruct явно, так как receiver method принимает тип MyStruct поэтому мы не можем сделать a.Sum(b)
> a.Sum(b.MyStruct)
> fmt.Println(a.Value)//7
> ```
Example of use:
> ```Go
>
> var cache = struct {
> 	sync.Mutex
> 	mapping map[string]string
> }{
> 	mapping: make(map[string]string),
> }
>
> //теперь мы можем делать lock и unclock легче
> cache.Lock()
> cache.Unlock()
> ```

### Method Values
Это способ превратить метод в функцию
>```Go
> x := a.mul(b)
> fun := a.mul()
> y = fun(b)
> // x == y
>```

## Encapsulation 
Если написать имя маленькими буквами то метод или поля станут приватными вне пакета
> ```Go
> type Counter struct{ n int }
> func (c * Counter) increment() { n++ }
> ``` 
## Interface
Предположим, у нас есть два разных класса, которые имеют что-то общее, например, круг и прямоугольник, у этих классов есть общий метод area
>```Go> 
> type circle struct {
> 	radius float64
> }
>
> type rect struct {
> 	width  float64
> 	height float64
> }
>
> func (r rect) area() float64 {
> 	return r.width * r.height
> }
>
> func (c circle) area() float64 {
> 	return math.Pi * c.radius * c.radius
> } 
> ```
и вы хотите создать слайс, в котором есть и circle и rect и чтобы у вас было возможность вызывать метод  area
> ```Go
> c := circle{radius: 4.5}
> r := rect{width: 5, height: 7}
> shapes := []my_type{c, r}}
> ```
my_type это тип который является интерфейсом у которого есть метод area. 
Любой класс который "наследуется" от интерфейса должен имеет все методы интерфейса
Теперь реализуем этот интерфейс: 

> ```Go
> type shape interface {
>    area() float64
> }
> c := circle{radius: 4.5}
> r := rect{width: 5, height: 7}
> shapes := []shape{c, r}
> for _, shape := range shapes{
>     fmt.Println(shape.area())
> }
>``` 
### Type Assertions
проверить что интерфейс является тем типом, который нам нужен
> ```Go
> var w io.Writer
> w = os.Stdout
> f := w.(*os.File) // succes
> c := w.(*bytes.Buffer) //panic - прогрмма упадет
> ```
Скастить один интерфейс к другому

> ```Go
> var w io.Writer
> w = os.Stdout
> rw := w.(io.ReadWrite)// succes rw = io.ReadWrite
> w = new(ByteCounter)
> rw = w.(io.ReadWriter)//panic программа упадет
> ```

### Type switches 
Это способ распознать тип интерфейса и если надо то скастить в базовый класс 
В примере ниже мы распознаем тип и делаем из типа string 
> ```Go
> func sqlQuote(x interface{}){
>   switch v := x.(type) {
>      case nil:
>         return nil
>      case int, uint:
>         return fmt.Sprintf("%d, v)
>      case bool:
>         if v {
>             return "TRUE"
>         }
>         return "FALSE"
>      default:
>         panic(fmt.Sprintf("unexpected type %T: %v", v, v)
>   }
> }
> ```
## Panic, defer 
Есть такая фича который называется panic. Это такая же фича как try catch. Когда кидается паника мы поднимаемся по стектрейсу и выполняем все defer
Пример: Здесь мы вызываем функцию callSomeFunc, которая вызывает панику. Поскольку перед вызовом этой функции мы открыли файл, необходимо обеспечить его закрытие. Однако в данном коде файл не будет закрыт.
> ```Go
> src, err := os.Open(file)
> if err != nil {
>     return
> }
> callSomeFunc()//panic
> src.Close()
> ```
Для того, чтобы закрыть файл нужен defer. Это флаг который ставиться перед вызовам функции. Она выполняется всегда когда программа падает с паникой. Все defer-ы выполняется в обратном порядке
> ```Go
> defer src.Close()
> ```
Аргументы для defer задаются в момент инициализаций 
Пример: 
> ```Go
> func a(){
>    i := 0
>    defer fmt.Println(i)
>    i++
>    return
> }
>
> a()//вывод: 0
> ```
##  Горутины
### Channels
Это способ создания переменных, который могу меняться и считываться с разных потоках
```Go
ch := make(chan int)
ch <- x//запись
x = <-ch //чтения
close(ch) // закрыть канал
//Если после закрытия канала попытаться записать что-то в него, то это вызовет панику
```
* Небуферизированный
тут в канал мы записываем значение и пока это не прочитают мы не сможем записать новые значение. Аналогично если мы хотим прочитать значение и там пусто то мы будем ждать пока не запишут туда что-то
```Go
ch := make(chan int)
```
* Буферизированный
тут аналогично предыдущему только тут размер не 0 как в предыдущем а 3  
```Go
ch := make(chan int, 3)
```
### Go
тут все очень просто, чтобы создать поток мы пишем перед вызовам функции/метода go 
```Go
go MyFunc()
```
Пример:
> ```Go
> func main() {
> 	naturals := make(chan int)
> 	squares := make(chan int)
> 
> 	go func() {
> 		for x := 0; ; x++ {
> 			naturals <- x
> 		}
> 	}()
> 
> 	go func() { // Этот горутин блокирует предыдущий, так как пока это не считает naturals то предыдущий горутин не сможет записать
> 		for {
> 			x := <-naturals
> 			squares <- x
> 		}
> 	}()
> 	for {
> 		fmt.Println(<-squares)
> 	}
> }
> ```
выше указанный пример будет работать бесконечно. Ниже будет пример как можно закрыть канал и как при чтении понять, что канал закрыть
> ```Go
> func main() {
> 	naturals := make(chan int)
> 	squares := make(chan int)
> 
> 	go func() {
> 		for x := 0; x < 100; x++ {
> 			naturals <- x
> 		}
>               close(naturals)
> 	}()
> ```
* Способы чтения из канала
1. 
>```Go
> 	go func() { // Этот горутин блокирует предыдущий, так как пока это не считает naturals то предыдущий горутин не сможет записать
> 		for {
> 			x, ok := <-naturals
>                       if !ok {
>                           break
>                       }
> 			squares <- x * x
> 		}
>               close(squares)
> 	}()
> 	for {
> 		fmt.Println(<-squares)
> 	}
> }
> ```

2. 
>```Go
> 	go func() { // Этот горутин блокирует предыдущий, так как пока это не считает naturals то предыдущий горутин не сможет записать
> 		for x := range naturals{//Этот способ намного удобнее в чтении
> 			squares <- x * x
> 		}
>               close(squares)
> 	}()
> 	for {
> 		fmt.Println(<-squares)
> 	}
> }
> ```

* Пример использование буферизированный канал
```Go
func f() int {
	response := make(chan int, 2)
	go func() {
		response <- 1
	}()
	go func() {
		response <- 2
	}()
	go func() {
		response <- 3
	}()
	return <-response
}
```
Если бы мы использовали небуферизированный канал, у нас могло бы возникнуть утечка памяти. Предположим, что в одной из горутин мы записали число и вернули его из функции "f". В этом случае две другие горутины ожидали бы своей очереди. Однако их очередь никогда бы не наступила, и это могло бы привести к утечке памяти. Если мы добавим буферизированный канал то первый запишется и когда мы считаем то, что записалась у нас освободится места для двух других врайтеров

* Parallel loop
Пример:
```Go
func reversePicture(filename string) {}

func changePicture(filenames []string) {
	for _, f := range filenames {
		go reversePicture(f)
	}
}
```
В Пример выше допущены некоторые ошибки :
1. Мы не контролируем количество горутин 
2. Мы выходим из функции не зная, что функция закончилась или нет

Корректная решения:
Чтобы избежать вторую проблему мы можем завести канал, который будет контролировать, чтобы мы не ушли пока не возьмем все результаты
```Go
func changePicture(filenames []string) {
	ch := make(chan struct{})
	for _, f := range filenames {
		go func() {
			reversePicture(f)
			ch <- struct{}{}
		}()
	}

	for range filenames {
		<-ch
	}
}
```
тут мы создали анонимную функцию, который делает выполняет функци потом записывает в канал. Но проблема этого когда в том, что горутины вызываются после окончания for и из-за этого у них у всех внутри будет названия последнего файла. Это проблемы можно решить двумя способами
1. Принимать названия файла как аргумент анонимный функции
```Go
go func(f string) {
   reversePicture(f)
  ch <- struct{}{}
}()
```
2. Записать названия переменный , который используем внутри перед функции в таком ввиду 
```Go
f:=f
go func() {
   reversePicture(f)
  ch <- struct{}{}
}()
```