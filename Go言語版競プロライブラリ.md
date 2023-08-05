# Go言語版競プロライブラリ

- [Go言語版競プロライブラリ](#go言語版競プロライブラリ)
	- [探索アルゴリズム](#探索アルゴリズム)
		- [二分探索](#二分探索)
			- [引数](#引数)
			- [返り値](#返り値)
			- [注意事項](#注意事項)
			- [参考資料](#参考資料)

## 探索アルゴリズム

### 二分探索

```go
func BinarySearch(negative, positive, dist interface{},
    IsContinue func(negative, positive, dist interface{}) bool,
    HowToMiddle func(negative, positive interface{}) interface{},
    IsPositive func(mid interface{}) bool) (interface{}, interface{})
```

#### 引数

- `negative, positive, dist interface{}`
  - 二分探索をする半開区間と探索範囲の下限を定義
    - `negative` : 条件を満たさない最大の数
    - `positive` : 条件を満たす最小の数
    - `dist` : `positive`と`negative`の差

- `IsContinue func(negative, positive, dist interface{}) bool`
  - 探索の続行条件を定義する
    - `return positive - negative > dist`などの形で書く

- `HowToMiddle func(negative, positive interface{}) interface{}`
  - 半開区間`[negative, positive)`について、区間の中央値の取り方を定義
    - `mid := negative + (positive - negative) / 2`などの形で書く

- `IsPositive func(mid interface{}) bool`
  - 半開区間`[negative, positive)`の中央値`mid`について条件を満たすか判定
    - `true` : `mid`はタスクの条件を満たす
    - `false` : `mid`はタスクの条件を満たさない

#### 返り値

- `negative` : 条件を満たさない最大の値
- `positive` : 条件を満たす最小の値

#### 注意事項

- `interface{}`で定義されているため、型アサーションでキャストして使う

#### 参考資料

- [二分探索アルゴリズムを一般化 〜 めぐる式二分探索法のススメ 〜](https://qiita.com/drken/items/97e37dd6143e33a64c8c)
