## STEP1
- 当初は二重ループで全ての組み合わせを調べる方法を考えた
- その後、target - nums[i] を探索することで無駄な探索を削減できると考えたため、その方針で進めた

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        vector<int> result(2, -1);
        for (int i=0; i<nums.size(); ++i) {
            int value = target - nums[i];
            auto iterator = find(nums.begin()+i+1, nums.end(), value);
            if (iterator != nums.end()) {
                int index = distance(nums.begin(), iterator);
                result[0] = i;
                result[1] = index;
                return result;
            }
        }
        return result;
    }
};
```

## STEP2
### 他の方のコードを参考にする
https://github.com/tokuhirat/LeetCode/pull/11/files
- 「complement = target - num」の部分について、変数名の付け方が参考になった

https://github.com/5ky7/arai60/pull/9/files
- ハッシュマップを利用する方法は思いつかなった
- unorder_mapは平均計算量、空間計算量がO(N)
- 「+」の両側にスペースを追加する
- 変数名でどのような値が入っているかが分かるようにする
- 最後まで回答が見つからなかった場合の例外処理も組み込む

### STEP1のコードをベースに修正
```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        vector<int> indices(2, -1);
        for (int i = 0; i < nums.size(); ++i) {
            int complement = target - nums[i];
            auto iterator = find(nums.begin() + i + 1, nums.end(), complement);
            if (iterator != nums.end()) {
                int index = distance(nums.begin(), iterator);
                indices[0] = i;
                indices[1] = index;
                return indices;
            }
        }
        return indices;
    }
};
```

### STEP1のコードを全面的に見直し
```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> num_to_index;
        for (int i = 0; i < nums.size(); ++i) {
            if (num_to_index.contains(target - nums[i])) {
                return {num_to_index[target - nums[i]], i};
            }
            num_to_index.insert({nums[i], i});
        }
        throw invalid_argument("Solution does not exist.");
    }
};
```

## STEP3
- 三回連続でアクセプト
```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> num_to_index;
        for (int i = 0; i < nums.size(); ++i) {
            if (num_to_index.contains(target - nums[i])) {
                return {num_to_index[target - nums[i]], i};
            }
            num_to_index.insert({nums[i], i});
        }
        throw invalid_argument("Solution does not exist.");
    }
};
```
