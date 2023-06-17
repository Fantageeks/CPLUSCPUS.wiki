## 1. STL 容器通用函數:

* .size(): 容器內元素個數
* .empty(): 判斷容器是否為空，傳回一個bool值
* .front(): 傳回容器的第一個元素
* .back(): 傳回容器的最後一個元素
* .begin(): 傳回指向容器的第一個元素指標:
* .end(): 指向容器最後一個元素的下一個位址指標
* a.swap(b): 交換兩個容器的內容
* ::iteractor: 迭代器

## 2. 迭代器: 
迭代器為廣義的指標

```
  vector<int>::iterator it;
  for (it=a.begin(); it!=a.end(); it++) {
      cout << *it <<endl;
  } 
```


## 3. Vector(向量)
* 動態大小陣列的順序容器(Sequence Container)．容器中元素為線性順序排列，透過位置存取對應的元素。
* 使用記憶體分配器動態處理儲存需求
* `#include <vector>`

  ### (1)創建
  ```
  vector<int> a; //創建一個空的陣列，資料型態為int
  vector<int> a(100); //元素個數為100，初值為0;
  vector<int> a(10, 666); //元素個數為10個，初值為666
  vector<int> b(a);  //b是a的複製
  vector<int> b(a.begin()+3, a.end()-3); 
  ```
  ### (2) 二維陣列的創建
  ```
  vector<int> a[5];
  ```
  ### (3) 增加資料
  ```
  //a.insert() 時間複雜度O(n) 效率低
  a.push_back(5); //尾部增加元素5
  a.insert(a.begin()+1, 10); //插入10
  a.insert(a.begin()+1, 5, 10); 插入5個10
  a.insert(a.begin()+1, b, b+3); 插入b向量的區間元素
  ```
  ### (4) 刪除
  ```
  a.pop_back(); //刪除向量中最後一個元素
  a.erase(a.begin()+1); //刪除指定位置的元素
  a.erase(a.begin()+3, a.end()-3); //刪除區間元素
  a.clear(); 清空
  ```
  ### (5) 改變向量大小: 比目前向量大填充預設值，比目前向量小捨棄後面部分
  ```
  a.resize(5);
  ```