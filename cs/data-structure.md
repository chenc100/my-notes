# 数据结构

## 一、树

- ### 1.树：树由 *根、分枝（边）、子树* 组成。因此为递归结构。

  ​	**结点为n个点树有n-1条边**

  ```mermaid
  graph TD
  root --> |brunch| childtree1
  root --> |brunch| childtree2
  ```

- 概念：

  - 结点层：根结点的层定义为**1**，其它依此类推；
  - 树的深度
  - 结点的度：结点**子树**的个数；
  - 树的度： 树中最大的结点度；
  - 叶子结点
  - 分枝节点：有孩子的节点/非树叶结点的结点
  - **二叉树**

- ### 2.树的存储结构：

  ```mermaid
  graph TD
  subgraph A
          direction TD
          a[A]
          B[FirstChildren]
          C[NextSibling]
      end
  ```

  FirstChildren指向第一个孩子，NextSibiling指向下一个姊妹。

  ```mermaid
  graph TD
  	subgraph A
          direction LR
          af[FirstChildren]
          an[NextSibling]
      end
   	subgraph B
          direction LR
          bf[FirstChildren]
          bn[NextSibling]
      end
   subgraph C
          direction LR
          cf[FirstChildren]
          cn[NextSibling]
      end 
   subgraph D
          direction LR
          df[FirstChildren]
          dn[NextSibling]
      end
  af --> B
  an --> NULL[NULL]
  bn --> C
  bf --> D
  cn --> n[NULL]
  cf --> n2[NULL]
  df --> null[NUll]
  dn --> null1[NULL]
  ```

  ***注意一般的树（无论几叉）都可以按此种方式表示为二叉树***

  上述存储结构存储的树为：

  ```mermaid
  graph TD
  A[A] --> B[B]
  A --> C[C]
  B --> D[D]
  ```

  

- ### 3.二叉树：是一种有序树，分左右子树

  - 满二叉树

  - 斜二叉树

  - 完全二叉树：允许最后一层不满，但必须**靠左连续排列**

  - 性质：

    - 1.第i层至多有多少节点？
  
      Q：满二叉树的情况：从上至下，从左至右编号，第i层第一个节点编号为   $2^{i-1}$,最后一个编号为$2^i-1$.于是共有$(2^i - (2^{i-1}-1) +1) = 2^{i-1}$

    - 2.深度为i的树最多有多少节点？

      Q：满二叉树：由1得：$2^i-1$.

    - 3.具有n个节点的**完全二叉树**深度为多少？

      Q：设深度为i：$2^{i-1}\le n<2^i-1$.则$i-1\le \log_2n< \log_2{(2^i-1)}<i$.

      所以$\log_2n$是一个介于$i-1$和$i$的数。$i-1= \lfloor\log_2n\rfloor$,$i=\lfloor\log_2n\rfloor+1$.

    - 4.对任意二叉树T，如果度数为0结点数**(叶子)**为$n_0$,度数为1的结点数为$n_1$,度数为2结点数为$n_2$，则$n_0=n_2+1$.

      Q：树T的边数为$n_0+n_1+n_2-1$.故$n_0+n_1+n_2-1=n_1+2\times n_2$.

      因此$n_0-1=n_2$.

  - 二叉树的遍历：前中后（**根访问的位置**）、按层级便利

    核心思想：**递归**

  - 二叉树的存储结构

    - 存放在数组中：
  
      1. 完全二叉树。按层级遍历即可。
    
      ```mermaid
      graph TD
      1[1] --> 2[2]
      1 --> 3[3]
      2 --> 4[4]
      2 --> 5[5]
      3 --> 6[6]
      3 --> 7[7]
      4 --> 8[8]
      4 --> 9[9]
      ```
  
      数组：
  
      | index | 0    | 1    | 2    | 3    | 4    | 5    | 6    | 7    | 8    |
      | ----- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
      | node  | 1    | 2    | 3    | 4    | 5    | 6    | 7    | 8    | 9    |
  
      **A：将完全二叉树存放在数组里面的好处（如何检索到姊妹和父母和子女）**？
  
      Q：结点序号为i的结点，其父母结点为$\lfloor \frac{i}{2}\rfloor$.其子女结点为$2i$与$2i+1$(若有).其姊妹结点为$i+1,i\%2=0;i-1,i\%2 =1$.
  
      2. 不是完全二叉树的情况
    
         ```mermaid
         graph TD
         1[1] --> 2[2]
         1 --> 3[3]
         2 --> 4[4]
         2 --> 5[5]
         3 --> |left|6[6]
         4 -->|right| 9[7]
         ```
    
         将普通二叉树*”补全“*为完全二叉树,并且重新排序：
    
         ```mermaid
         graph TD
         1[1] --> 2[2]
         1 --> 3[3]
         2 --> 4[4]
         2 --> 5[5]
         3 --> 6[6]
         3 -.-> 7[7]
         4 -.-> 8[8]
         4 --> 9[9]
         ```
    
         数组：
    
         | index | 0    | 1    | 2    | 3    | 4    | 5    | 6    | 7    | 8    |
         | ----- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
         | node  | 1    | 2    | 3    | 4    | 5    | 6    | null | null | 9    |
    
         寻找姊妹父母子女方法同上，找到null时说明没有。
    
    - 存放在链表中：
    
      ```mermaid
      graph TD
      subgraph A
      	direction TD
      	1[leftSibling]
      	2[data]
      	3[rigSibling]
      	end
      ```
    
      例如：
    
      ```mermaid
      graph TD
      subgraph A
      	direction LR
      	a1[lSibling]
      	a2[data]
      	a3[rSibling]
      	end
      subgraph B
      	direction LR
      	b1[lSibling]
      	b2[data]
      	b3[rSibling]
      	end
      subgraph C
      	direction LR
      	c1[lSibling]
      	c2[data]
      	c3[rSibling]
      	end
      subgraph D
      	direction LR
      	d1[lSibling]
      	d2[data]
      	d3[rSibling]
      	end
      subgraph E
      	direction LR
      	e1[lSibling]
      	e2[data]
      	e3[rSibling]
      	end
      a1 --> d2
      a3 --> b2
      d3 --> e2
      b1 --> c2
      d1 --> n1[NULL]
      b3 --> n2[NULL]
      e1 --> n3[NULL]
      e3 --> n4[NULL]
      c1 --> n5[NULL]
      c2 --> n6[NULL]
      ```
    
      上述结构是：
    
      ```mermaid
      graph TD
      a[A] --> d[D]
      a --> B[B]
      d[D] --> |right|e[E]
      B --> |left|c[C]
      ```
    
  - 二叉树的遍历
  
    - 先序遍历（递归）
  
      ```c
      void PreOrder(BinaryTree bt){
        if (bt){
          printf("%d\n",bt -> data);
          PreOrder(bt->lSibling);
          PreOrder(bt->rSibling);
        }
      }
      ```
  
      中、后序遍历类似
  
      ⚠️前中后序遍历路线相同，每个结点都会碰到三次，只不过是访问的时机不同。**前序:第一碰到就访问；中序：第二次碰到访问；后序：第三次碰到访问**
  
      ![BinaryTree](BinTree.png)
  
    - 非递归遍历：使用堆栈**中序遍历**
  
      ```mermaid
      graph TD
      a[结点入栈] --> e[有左孩子，左孩子入栈]
      a --> b[无左孩子]
      b --> c[出栈，找其右孩子]
      c --> h[无右孩子，再弹一个结点，找弹出结点的右孩子]
      c --> i[有右孩子，弹右孩子]
      
      
      ```
      
      
      
      
      
      
      
      
    
    
    
    
    
    
    
    
    
    
    
    
  
  