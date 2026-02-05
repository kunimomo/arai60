## STEP1
- 括弧の組み合わせが与えられて、その対応と順序が正しいかを判定する問題
- 当初 `stack` を利用しない方法で解いていたが、正答できないケースがあったため、途中で `stack` を用いる方法に切り替えた。前者のコードは残していなかった。
- 時間計算量：O(n)
- 空間計算量：O(n)

```cpp
class Solution {
public:
    bool isValid(string s) {
        stack<char> parentheses;
        for (char c : s) {
            if (c == '(' || c == '[' || c == '{') {
                parentheses.push(c);
            } else {
                char top = parentheses.top();
                if ((top == '(' && c == ')')
                    || (top == '[' && c == ']')
                    || (top == '{' && c == '}')) {
                    parentheses.pop();
                }
            }
        }
        return parentheses.empty();
    }
};
```

## STEP2
### 他の方のコードを参考にする
https://github.com/liruly/leetcode/pull/8/changes
- `unordered_map` を使って解く方法
- 条件分岐の箇所が読みやすくなる

https://github.com/5103246/LeetCode_Arai60/pull/6/changes
- `open_bracket` や `bracket_pair` など変数の付け方が参考になった

```cpp
class Solution {
public:
    bool isValid(string s) {
        stack<char> open_bracket;
        unordered_map<char,char> bracket_pair = {
            {'(', ')'},
            {'{', '}'},
            {'[', ']'}
        };
        
        for (char c : s) {
            if (bracket_pair.contains(c)) {
                open_bracket.push(c);
                continue;
            }
            if (open_bracket.empty() || 
                bracket_pair.at(open_bracket.top()) != c) {
                return false;
            }
            open_bracket.pop();
        }
        return open_bracket.empty();
    }
};
```

## STEP3
- STEP2の方法で3回連続でアクセプト