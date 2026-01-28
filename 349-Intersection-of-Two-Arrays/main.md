## STEP1
- 2つの整数配列が与えられ、それらの共通部分を表す配列を返す問題。結果に含まれる各要素は一意とし、順序は任意で良い。
- 問題文の条件から`unordered_set`を使うこととした。
- 下記の時間計算量となる解法しか思いつかなかった。
- 時間計算量：O(nums1.size() * nums2.size())
- 空間計算量：O(min(nums1.size(), nums2.size()))

```cpp
class Solution {
public:
    vector<int> intersection(vector<int>& nums1, vector<int>& nums2) {
        unordered_set<int> intersection_numbers;
        for (int i = 0; i < nums1.size(); ++i) {
            if (find(nums2.begin(), nums2.end(), nums1[i]) != nums2.end()) {
                intersection_numbers.insert(nums1[i]);
            }
        }
        return vector<int>(intersection_numbers.begin(), intersection_numbers.end());
    }
};
```

## STEP2
### 他の方のコードを参考にする
https://github.com/dxxsxsxkx/leetcode/pull/13/files
- `set_intersection`関数を使って解く方法

```cpp
class Solution {
public:
    vector<int> intersection(vector<int>& nums1, vector<int>& nums2) {
        set<int> set1(nums1.begin(), nums1.end());
        set<int> set2(nums2.begin(), nums2.end());
        vector<int> intersection_numbers;

        std::set_intersection(
            set1.begin(), set1.end(),
            set2.begin(), set2.end(),
            back_inserter(intersection_numbers)
        );
        return intersection_numbers;
    }
};
```

https://github.com/hemispherium/LeetCode_Arai60/pull/13
- 先に片方の配列を一意にしてからもう片方の配列を走査する方法
- count()の戻り値が0以外の時、条件式として`true`と評価される
- 時間計算量：O(nums1.size() + nums2.size())
- 空間計算量：O(nums1.size() + intersection.size())

```cpp
class Solution {
public:
    vector<int> intersection(vector<int>& nums1, vector<int>& nums2) {
        unordered_set<int> set1(nums1.begin(), nums1.end());
        unordered_set<int> intersection;

        for (int num2 : nums2) {
            if (set1.count(num2)) {
                intersection.insert(num2);
            }
        }

        return vector<int>(intersection.begin(), intersection.end());
    }
};
```

## STEP3
- STEP2の先に片方の配列を一意にする方法で3回連続でアクセプト

## STEP4
- STEP2のコードだと一度`unordered_set`に中間結果を保持して、最後に`vector`へコピーする形となる
- 最初から`vector`で結果を保持する形にすればより効率的になる

```cpp
class Solution {
public:
    vector<int> intersection(vector<int>& nums1, vector<int>& nums2) {
        unordered_set<int> set1(nums1.begin(), nums1.end());
        vector<int> intersection;

        for (int num2 : nums2) {
            if (set1.erase(num2)) {
                intersection.push_back(num2);
            }
        }

        return intersection;
    }
};
```
