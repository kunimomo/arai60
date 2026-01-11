## STEP1
- ある文字列が別の文字列の部分列となっているかを判定する問題
- 計算量が多くなるが、他の解法がすぐに思いつかなかったので二重ループで実装を行なった

```cpp
class Solution {
public:
    bool isSubsequence(string s, string t) {  
        int match_count = 0;
        int t_index = 0;
        for (int i = 0; i < s.length(); ++i) {
            for (; t_index < t.length(); ++t_index) {
                if (s[i] == t[t_index]) {
                    ++match_count;
                    ++t_index;
                    break;
                }
            }
        }
        return match_count == s.size();
    }
};
```

## STEP2
### 他の方のコードを参考にする
https://github.com/Ryotaro25/leetcode_first60/pull/62/files
- `s`が`t`の中で順序を保って現れるかを確認する問題なので、一度の走査で問題ない
- 与えられる引数の命名を`subsequence`、`text` のように分かりやすいものとする

```cpp
class Solution {
public:
    bool isSubsequence(string subsequence, string text) {  
        int subsequence_index = 0;

        for (int i = 0; i < text.size(); ++i) {
            if (subsequence_index == subsequence.size()) {
                break;
            }

            if (subsequence[subsequence_index] == text[i]) {
                ++subsequence_index;
            }
        }

        return subsequence_index == subsequence.size();
    }
};
```

https://github.com/potrue/leetcode/pull/57/files
- イテレータを使用する方法が参考になった

```cpp
class Solution {
public:
    bool isSubsequence(string& subsequence, string& text) {  
        auto subsequence_it = subsequence.begin();
        auto text_it = text.begin();

        while(subsequence_it != subsequence.end() && text_it != text.end()) {
            if (*subsequence_it == *text_it) {
                ++subsequence_it;
            }
            ++text_it;
        }
        
        return subsequence_it == subsequence.end();
    }
};
```

## STEP3
- インデックスを使用するパターンとイテレータを使用するパターンの両方で、3回連続でアクセプト