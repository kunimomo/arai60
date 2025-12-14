## STEP1
- 株式の配列が与えられ、ある日に株を購入し、後の別日に売却したときの最大利益を求める問題。利益が出ない場合は0を返す。
- 最安値(買値)とその時点の最大利益を更新することで解答が求められると考えた。

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int min = INT_MAX;
        int max_profit = 0;

        for (int price : prices) {
            if (price < min) {
                min = price;
            }

            if (price - min > max_profit) {
                max_profit = price - min;
            }
        }

        return max_profit;
    }
};
```

## STEP2
### 他の方のコードを参考にする
https://github.com/5103246/LeetCode_Arai60/pull/35/files
- 解き方の方向性は似ていた
- max関数とmin関数を使用しており、if文で分岐させるよりも直感的に理解しやすいコードになっていると感じた。
    - ChatGPTに処理のオーバーヘッドに差が出るのか聞いてみたが、結論としては比較回数が本質的に同じなので、コンパイラによる最適化後の性能は同等と回答があった。max関数とmin関数もインライン展開(関数呼び出しをせずに、関数の中身をその場に直接埋め込む最適化)がされるとの事。

https://github.com/ryosuketc/leetcode_grind75/pull/4/files
- min_priceという変数名を参考にする

### STEP1のコードを修正
```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int min_price = INT_MAX;
        int max_profit = 0;

        for (int price : prices) {
            max_profit = std::max(max_profit, price - min_price);
            min_price = std::min(min_price, price);
        }

        return max_profit;
    }
};
```

## STEP3
- 三回連続でアクセプト