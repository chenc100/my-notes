# 数据结构

## 一、树

- 1. 树：树由 *根、分枝（边）、子树* 组成。因此为递归结构。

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

- 2. 树的存储结构：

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

  

- 3. 二叉树：是一种有序树，分左右子树

  - 满二叉树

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

      Q：$n = n_0+n_1+n_2$. 分枝节点共有$n-1$个，故$$. 分支结点总数

      

      

      

      

      

  