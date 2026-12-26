# 41343146

## 作業一：Ackermann Function

## 解題說明

本題使用遞迴與非遞迴兩種方式計算 Ackermann 函數，並比較輸出的答案。

### 解題策略

1. 遞迴函式：依 m、n 是否為 0 分成三種情況，按照公式呼叫下一次計算。
2. 非遞迴函式：使用堆疊記錄尚未完成的運算，先完成內層計算，再處理外層計算。

公式如下：

- m = 0：A(m,n) = n + 1。
- m > 0、n = 0：A(m,n) = A(m-1,1)。
- m > 0、n > 0：A(m,n) = A(m-1,A(m,n-1))。

## 程式實作

檔案為 p1.cpp，遞迴和非遞迴版本放在同一個程式中。非遞迴使用 vector 的 push_back、back 和 pop_back 操作堆疊。

```cpp
#include <iostream>   // 載入輸入輸出功能，等等會用到 cin、cout、cerr
#include <vector>     // 載入 vector，等等非遞迴版本會拿它當堆疊使用

using Value = unsigned long long;  
// 幫 unsigned long long 取一個比較短的名字叫 Value
// unsigned long long：只能存 0 和正整數，而且可以存很大的數字


// 這是 Ackermann 函數的「遞迴版本」
Value ackermannRecursive(unsigned m, Value n) {

    // 如果 m == 0
    // 根據公式 A(0, n) = n + 1
    if (m == 0) return n + 1;

    // 如果 m 不是 0，但 n == 0
    // 根據公式 A(m, 0) = A(m - 1, 1)
    if (n == 0) return ackermannRecursive(m - 1, 1);

    // 如果 m > 0 而且 n > 0
    // 根據公式 A(m, n) = A(m - 1, A(m, n - 1))
    // 會先算裡面的 A(m, n - 1)，再把結果丟給外面的 A(m - 1, ...)
    return ackermannRecursive(m - 1, ackermannRecursive(m, n - 1));
}


// 這是 Ackermann 函數的「非遞迴版本」
Value ackermannIterative(unsigned m, Value n) {

    // 建立一個 vector，名字叫 pending
    // 一開始先把 m 放進去
    // 這個 vector 用來模擬遞迴時系統幫我們保存的工作
    std::vector<unsigned> pending{m};

    // 只要 pending 裡面還有東西，就繼續計算
    while (!pending.empty()) {

        // 取得 pending 最後面的一個數字
        // 可以把它想成目前要處理的 m
        unsigned current = pending.back();

        // 把剛剛取得的最後一個數字刪掉
        pending.pop_back();

        // 如果目前的 m（current）是 0
        if (current == 0) {

            // A(0, n) = n + 1
            // 所以直接讓 n 加 1
            ++n;

        // 如果 current 不是 0，但是 n == 0
        } else if (n == 0) {

            // 根據 A(m, 0) = A(m - 1, 1)
            // 所以先把 n 改成 1
            n = 1;

            // 接下來要處理 m - 1
            // 所以把 current - 1 放進 pending
            pending.push_back(current - 1);

        // 如果 current > 0，而且 n > 0
        } else {

            // 原公式：
            // A(m, n) = A(m - 1, A(m, n - 1))
            //
            // 因為 vector 這裡當成堆疊使用
            // 最後放進去的東西會最先被拿出來
            // 所以先放「外層」的 m - 1
            pending.push_back(current - 1);

            // 再放「內層」的 m
            // 因為它最後放，所以等等會先被處理
            pending.push_back(current);

            // 內層是 A(m, n - 1)
            // 所以先讓 n 減 1
            --n;
        }
    }

    // pending 全部處理完後
    // n 就是最後算出來的 Ackermann 結果
    return n;
}


// 主程式從這裡開始
int main() {

    // 宣告兩個 long long 整數 m 和 n
    // 用來接收使用者輸入
    long long m, n;

    // 顯示提示文字，叫使用者輸入 m 和 n
    std::cout << "Enter m and n: ";

    // std::cin >> m >> n：讀取使用者輸入
    // !(...)：如果讀取失敗
    // m < 0 || n < 0：或者 m、n 有任何一個是負數
    if (!(std::cin >> m >> n) || m < 0 || n < 0) {

        // 顯示錯誤訊息
        std::cerr << "Error: enter two nonnegative integers.\n";

        // 回傳 1，代表程式發生錯誤並結束
        return 1;
    }

    // 因為 Ackermann 函數成長速度非常誇張
    // 所以限制測試範圍，避免程式跑太久或爆掉
    if (m > 3 || n > 6) {

        // 如果 m > 3 或 n > 6，就顯示錯誤訊息
        std::cerr << "Error: demo range is 0 <= m <= 3, 0 <= n <= 6.\n";

        // 結束程式
        return 1;
    }

    // 呼叫「遞迴版本」的 Ackermann
    // static_cast<unsigned>(m) 是把 m 轉成 unsigned 型態
    // 然後把算出來的答案印出來
    std::cout << "Recursive: "
              << ackermannRecursive(static_cast<unsigned>(m), n)
              << '\n';

    // 呼叫「非遞迴版本」的 Ackermann
    // 同樣把 m 轉成 unsigned
    // 最後印出計算結果
    std::cout << "Nonrecursive: "
              << ackermannIterative(static_cast<unsigned>(m), n)
              << '\n';
}

```

## 效能分析

Ackermann 的計算量與 m、n 都有關，不能直接統一寫成 O(log n) 或 O(2^n)。設 C 為遞迴版本的呼叫次數、D 為最大呼叫深度，L 為非遞迴的迴圈次數、S 為堆疊最大項數。

| 版本 | 時間複雜度 | 額外空間 | 說明 |
| --- | --- | --- | --- |
| 遞迴 | O(C) | O(D) | 每次呼叫進行判斷，再處理子問題 |
| 非遞迴 | O(L)，vector 追加採攤銷成本 | O(S) | 用堆疊保存待處理的工作 |

非遞迴只是改成自己用堆疊記錄工作，該算的還是要算，所以不一定比較快。Ackermann 的參數稍微變大就可能跑很久，甚至讓堆疊記憶體爆掉，因此程式先限制 0 ≤ m ≤ 3、0 ≤ n ≤ 6。

## 測試與驗證

### 測試案例

| 輸入 m、n | 預期結果 | 遞迴輸出 | 非遞迴輸出 |
| --- | --- | --- | --- |
| 0 3 | 4 | 4 | 4 |
| 1 0 | 2 | 2 | 2 |
| 2 1 | 5 | 5 | 5 |
| 3 2 | 29 | 29 | 29 |
| 3 4 | 125 | 125 | 125 |

輸入 5 1 時，因為超過程式的示範範圍，會顯示範圍錯誤，不會進入計算。
<img width="974" height="228" alt="image" src="https://github.com/user-attachments/assets/65f28c91-4b20-43f2-acae-a8445df7cfd0" />


### 結論

1. 測試中兩種版本得到相同答案，包含 m=0、n=0 與兩者皆不為零的情況。
2. 用 unsigned long long 也不是什麼數字都裝得下，超出上限會發生溢位；改用堆疊也不代表記憶體不會爆掉。
3. 參數增加時運算量成長很快，因此保留輸入範圍限制。

## 申論及開發報告

### 1. 堆疊的使用方式

遞迴時，系統會幫忙記住還沒算完的部分；非遞迴就要自己記。這裡把 vector 當成堆疊，簡單來說就是最後放進去的工作先拿出來算。

遇到 A(m-1,A(m,n-1)) 時，先放入外層的 m-1，再放入內層的 m，並將 n 減 1。因為後進先出的關係，內層會先被處理，得到的值再接著用於外層；堆疊清空就表示工作全部完成。

### 2. 實作分析

| 項目 | 說明 |
| --- | --- |
| 遞迴寫法 | 接近數學定義，容易確認三個條件 |
| 非遞迴寫法 | 必須注意入堆疊的先後順序 |
| 資料保存 | 堆疊保存待處理的 m，n 則隨計算更新 |
| 執行限制 | 兩個版本都會受到時間、記憶體及整數範圍限制 |

### 3. 優缺點

**優點：** 遞迴方便對照公式，非遞迴則能明確看出未完成工作的保存與處理順序。

**缺點：** 非遞迴要自己顧好堆疊順序，寫起來比較麻煩，參數太大時一樣可能跑太久或記憶體不夠。

### 4. 改進方向

可以加入呼叫次數、迴圈次數和堆疊最大大小的統計，觀察兩種寫法的差異，也可針對已知的特殊情況使用公式，但需另外說明這與逐步依定義計算的差別。

---

## 作業一：Power Set

## 解題說明

使用遞迴列出集合的所有子集合。例如集合 {a,b} 的冪集合包含空集合、{a}、{b} 和 {a,b}。

### 解題策略

每個元素都有「選取」和「不選取」兩種可能。程式用 index 表示目前處理的位置，用 chosen 保存已選的元素。

先遞迴處理不選取的情況，再加入目前元素處理選取的情況，完成後移除該元素，恢復原本狀態。當所有元素都處理完，就輸出這次的子集合。

## 程式實作

檔案為 p2.cpp。此版本保留輸入順序，重複元素會被拒絕，不是先排序再刪除重複值。

```cpp
#include <iostream>       // 載入輸入輸出功能，例如 cin、cout、cerr
#include <string>         // 載入 string，讓我們可以使用字串
#include <unordered_set>  // 載入 unordered_set，用來檢查有沒有輸入重複元素
#include <vector>         // 載入 vector，用來存元素和目前選到的元素


// 這個函式負責把「一個子集合」印出來
// chosen 裡面放的就是目前選到的元素
void printSubset(const std::vector<std::string>& chosen) {

    // 先印出左大括號 {
    std::cout << '{';

    // 從 chosen 的第 0 個元素開始，一個一個印
    for (std::size_t i = 0; i < chosen.size(); ++i) {

        // 如果不是第一個元素
        // 就先印 ", "
        // 例如 {A, B, C}
        if (i != 0) std::cout << ", ";

        // 印出目前第 i 個元素
        std::cout << chosen[i];
    }

    // 所有元素印完後，印出 } 並換行
    std::cout << "}\n";
}


// 這個函式負責用「遞迴」產生所有子集合
//
// elements：原本所有元素
// index：目前正在決定第幾個元素
// chosen：目前已經選進子集合的元素
void powerSet(const std::vector<std::string>& elements,
              std::size_t index,
              std::vector<std::string>& chosen) {

    // 如果 index 已經等於元素總數
    // 代表每個元素都已經決定「選」或「不選」了
    if (index == elements.size()) {

        // 把目前完成的子集合印出來
        printSubset(chosen);

        // 這條路已經走到底了，所以回去上一層
        return;
    }


    // ===== 第一種選擇：不要目前這個元素 =====

    // 不把 elements[index] 加進 chosen
    // 直接處理下一個元素
    powerSet(elements, index + 1, chosen);


    // ===== 第二種選擇：要目前這個元素 =====

    // 把目前元素加入 chosen
    chosen.push_back(elements[index]);

    // 接著處理下一個元素
    powerSet(elements, index + 1, chosen);


    // 把剛剛加入的元素刪掉
    // 這叫「回溯」
    // 目的是把 chosen 恢復成進入這一層之前的樣子
    chosen.pop_back();
}


// 主程式從這裡開始
int main() {

    // n 代表使用者要輸入幾個元素
    int n;

    // 提示使用者輸入元素數量
    std::cout << "Number of elements (0-16): ";

    // std::cin >> n：讀取 n
    //
    // 如果：
    // 1. 輸入失敗
    // 2. n < 0
    // 3. n > 16
    // 任何一個成立，就進入 if
    if (!(std::cin >> n) || n < 0 || n > 16) {

        // 顯示錯誤訊息
        std::cerr << "Error: enter an integer from 0 to 16.\n";

        // 結束程式，1 代表發生錯誤
        return 1;
    }


    // 建立一個 vector
    // 用來存使用者輸入的所有元素
    std::vector<std::string> elements;


    // 建立 unordered_set
    // 用來檢查使用者有沒有輸入重複的元素
    std::unordered_set<std::string> seen;


    // 提示使用者輸入元素
    std::cout << "Enter distinct elements separated by spaces: ";


    // 執行 n 次
    // 也就是讀取 n 個元素
    for (int i = 0; i < n; ++i) {

        // 建立一個字串 item
        // 暫時存目前輸入的元素
        std::string item;


        // 讀取一個元素放進 item
        // 如果讀取失敗，代表輸入的元素數量不夠
        if (!(std::cin >> item)) {

            // 顯示錯誤訊息
            std::cerr << "Error: missing element.\n";

            // 結束程式
            return 1;
        }


        // seen.insert(item)
        // 嘗試把 item 放進 seen
        //
        // .second 會告訴我們「有沒有成功加入」
        //
        // 如果 item 原本不存在：
        // .second == true
        //
        // 如果 item 已經存在：
        // .second == false
        //
        // 前面的 ! 是取反
        // 所以這裡代表「如果元素重複」
        if (!seen.insert(item).second) {

            // 顯示錯誤訊息
            std::cerr << "Error: set elements must be distinct.\n";

            // 結束程式
            return 1;
        }


        // 確定沒有重複後
        // 把這個元素加入 elements
        elements.push_back(item);
    }


    // 印出標題
    // 前面的 \n 代表先換一行
    std::cout << "\nPower set:\n";


    // 建立 chosen
    // 用來記錄「目前這條遞迴路線選了哪些元素」
    //
    // 一開始什麼都還沒選，所以是空的
    std::vector<std::string> chosen;


    // 開始產生 Power Set
    //
    // elements：全部元素
    // 0：從第 0 個元素開始
    // chosen：目前選到的元素
    powerSet(elements, 0, chosen);


    // Power Set 的子集合數量一定是 2^n
    //
    // 1ULL << n
    // 就是把二進位的 1 往左移 n 格
    // 效果等於 2^n
    //
    // 例如：
    // n = 3
    // 1 << 3
    // 0001 → 1000
    // 1000 的十進位就是 8
    std::cout << "Total subsets: " << (1ULL << n) << '\n';
}

```

## 效能分析

設集合有 n 個元素，將單一元素的輸出視為固定大小。

| 操作 | 時間複雜度 | 額外空間 | 說明 |
| --- | --- | --- | --- |
| printSubset | O(n+1) | O(1) | 最多輸出 n 個元素 |
| powerSet，包含輸出 | O((n+1) × 2^n) | O(n+1) | 列出 2^n 個子集合，遞迴深度與選取資料皆為線性 |

一般 n ≥ 1 時，可將完整列印時間寫為 O(n × 2^n)，額外空間為 O(n)。程式逐一輸出，不保存全部子集合；若元素字串很長，還要計入字元輸出的成本。

## 測試與驗證

### 測試案例

| 輸入 | 預期結果 | 實際結果 |
| --- | --- | --- |
| 0 | 1 個空集合 | 相同 |
| 1 a | 2 個子集合 | 相同 |
| 2 a b | 4 個子集合 | 相同 |
| 3 a b c | 8 個子集合 | 相同 |
| 3 a b b | 顯示元素重複錯誤 | 相同 |

輸入 3 a b c 時，輸出順序如下：

<img width="982" height="406" alt="image" src="https://github.com/user-attachments/assets/d02f17b0-fe99-4091-812d-fc92f8a13ab6" />


### 結論

1. 每個元素分成選與不選兩條分支，n 個元素會列出 2^n 個子集合。
2. 空集合也有一個子集合，就是空集合本身。
3. 子集合的輸出順序由遞迴分支決定，不影響內容是否完整。

## 申論及開發報告

### 1. 遞迴與回溯的使用方式

每次遞迴只決定目前這一個元素是否加入，下一個元素交給下一層處理，因此不需要事先寫出所有組合。

選到元素就用 push_back 放進去，這條路走完後再用 pop_back 拿掉，等於把現場恢復原狀。不然上一條路選過的元素會留著，下一組答案就可能亂掉。只要輸入的元素沒有重複，每一種選法就只會走到一次。

### 2. 實作分析

| 項目 | 說明 |
| --- | --- |
| 位置記錄 | index 表示下一個需要決定的元素 |
| 狀態保存 | chosen 保存目前選取的元素 |
| 終止條件 | index 等於元素數量時，輸出一個子集合 |
| 輸入檢查 | 使用 unordered_set 檢查重複元素，並限制最多 16 個元素 |

### 3. 優缺點

**優點：** 選與不選的分支容易理解，逐一輸出也不用儲存整份冪集合。

**缺點：** 元素多一個，子集合數量就翻倍，就算沒有一次存下全部答案，光是印出來也可能等很久。

### 4. 改進方向

可以增加輸出到檔案或限制子集合大小的選項；若只需要知道數量，可以另外提供 2^n 的計數模式，但這不等於已經列出所有子集合。

## 編譯與執行

兩題各有自己的 main，應分別編譯：

```shell
g++ -std=c++11 -Wall -Wextra -pedantic p1.cpp -o p1
g++ -std=c++11 -Wall -Wextra -pedantic p2.cpp -o p2
```

本次核對使用 Visual Studio 2022 MSVC，參數為 `/EHsc /O2 /W4 /std:c++14 /utf-8`。

