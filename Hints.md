### string
1. **цифра**: `unicode.IsDigit(rune(s[0]))`
2. **Подстрока**: `s = s[0:5]`
3. **convert**: `strconv.Atoi(s)`
4. **replace**: `strings.ReplaceAll(s, " ", "")`
5. **build**: `res := make([]rune, 0) for _, c := range s {res = append(res, c)} return string(res)`
### slice
1. **reverse**: `slices.Reverse(sl)`
2. **sort**
 * `sort.Ints(arr)`
 * `sort.Slice(employees, func(i, j int) bool {
        return employees[i].Age < employees[j].Age
    })`

### Priority Queue
```golang
type MaxHeap []int

func (h MaxHeap) Len() int           { return len(h) }
func (h MaxHeap) Less(i, j int) bool { return h[i] > h[j] }
func (h MaxHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *MaxHeap) Push(x interface{}) {
    *h = append(*h, x.(int))
}
func (h *MaxHeap) Pop() interface{} {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[0 : n-1]
    return x
}
func main() {
    h := &MaxHeap{}
    heap.Init(h)
    heap.Push(h, 5)
    max := heap.Pop(h).(int)
}
```
