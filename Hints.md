### string
1. **цифра**: `unicode.IsDigit(rune(s[0]))`
2. **Подстрока**: `s = s[0:5]`
3. **convert**: `strconv.Atoi(s)`
4. **replace**: `strings.ReplaceAll(s, " ", "")`
5. **build**: `res := make([]rune, 0) for _, c := range s {res = append(res, c)} return string(res)`
### slice
1. **reverse**: `slices.Reverse(sl)`
