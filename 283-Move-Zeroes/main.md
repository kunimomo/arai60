## STEP1
- ある数字の配列が与えられる。配列の中の「0」を末尾に移動させる問題
- 配列の中の「0」の数を数えたのちに一度配列から「0」を削除。最後に配列の末尾に「0」を数えた分だけ追加する形で解いた。あまりスマートな解き方ではない気がした
- 時間計算量：O(N)
- 空間計算量：O(1)

```cpp
class Solution {
public:
    void moveZeroes(vector<int>& nums) {
        int zero_count = 0;

        for (int num : nums) {
            if (num == 0) {
                ++zero_count;
            }
        }

        nums.erase(remove(nums.begin(), nums.end(), 0), nums.end());

        for (int i = 0; i < zero_count; ++i) {
            nums.push_back(0);
        }
    }
};
```

## STEP2
### 他の方のコードを参考にする
https://github.com/potrue/leetcode/pull/54/files
- `swap`関数を使って数字を入れ替える方法

```cpp
class Solution {
public:
    void moveZeroes(vector<int>& nums) {
        int non_zero_index = 0;
        for (int i = 0; i < nums.size(); ++i) {
            if (nums[i] != 0) {
                std::swap(nums[i], nums[non_zero_index]);
                ++non_zero_index;
            }
        }
    }
};
```

https://github.com/usatie/leetcode/pull/3/files
- イテレータを使用する方法もある

```cpp
class Solution {
public:
    void moveZeroes(vector<int>& nums) {
        auto non_zero_it = nums.begin();

        for (auto it = nums.begin(); it < nums.end(); ++it) {
            if (*it != 0) {
                std::iter_swap(it, non_zero_it);
                ++non_zero_it;
            }
        }
    }
};
```

- 「0」でない要素を先頭から順に詰めていき、残った部分を「0」で上書きする方法

```cpp
class Solution {
public:
    void moveZeroes(vector<int>& nums) {
        auto non_zero_it = nums.begin();

        for (int num : nums) {
            if (num != 0) {
                *non_zero_it = num;
                ++non_zero_it;
            }
        }

        std::fill(non_zero_it, nums.end(), 0);
    }
};
```

## STEP3
- STEP2のイテレータを使用する方法で3回連続でアクセプト