## STEP1
- 文字列の中から最初の重複がない
文字を見つけて、その文字のインデックスを求める問題。該当の文字が見つからない場合は-1を返す。
- 各文字の出現回数を求めて、最初に出現回数が1回である文字がどれかを判定する方針とした。

```cpp
class Solution {
public:
    int firstUniqChar(string s) {
        unordered_map<char, int> char_to_index;

        for (char c : s) {
            char_to_index[c]++;
        }

        for (int i = 0; i < s.size(); ++i) {
            if (char_to_index[s[i]] == 1) {
                return i;
            }
        }

        return -1;
    }
};
```

## STEP2
### 他の方のコードを参考にする
https://github.com/Apo-Matchbox/LeetCode_Practice/pull/27/files
- 'a'〜'z'に対応する文字が何回出現するかを確認する方法
- 'a'〜'z' は連続した文字コードで定義されているため、文字コードの差を使って数値に変換できる  
    - 例: 'b' - 'a' == 1
- 文字の種類が固定なので、vector より array の方が良さそう
- {}で全要素を0で初期化できる
- size_t は符号なし型、int は符号あり型である。static_cast により型を明示的にそろえることで、符号違いによる比較を安全に回避できる

```cpp
class Solution {
public:
  int firstUniqChar(string s) {
    std::array<int, 26> frequency{};

    for (char c : s) {
      frequency[c - 'a']++;
    }

    for (int i = 0; i < static_cast<int>(s.size()); ++i) {
      if (frequency[s[i] - 'a'] == 1) {
        return i;
      }
    }

    return -1;
  }
};
```

## STEP3
- 三回連続でアクセプト。書き方は特に問題なさそうだったため、STEP1のコードで進めた。