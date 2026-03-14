You are given the root of a binary tree, and your task is to return its top view. The top view of a binary tree is the set of nodes visible when the tree is viewed from the top.

Note:

Return the nodes from the leftmost node to the rightmost node.
If multiple nodes overlap at the same horizontal position, only the topmost (closest to the root) node is included in the view. 
Examples:
```
Input: root = [1, 2, 3]
Output: [2, 1, 3]
Explanation: The Green colored nodes represents the top view in the below Binary tree.
 ```
```
Input: root = [10, 20, 30, 40, 60, 90, 100]
Output: [40, 20, 10, 30, 100]
Explanation: The Green colored nodes represents the top view in the below Binary tree.
```

Constraints:
1 ≤ number of nodes ≤ 105
1 ≤ node->data ≤ 105


```cpp
/*
class Node {
  public:
    int data;
    Node* left;
    Node* right;

    Node(int val) {
        data = val;
        left = nullptr;
        right = nullptr;
    }
};
*/

class Solution {
  public:
    vector<int> topView(Node *root) {
          map<int,int> mp;
        queue<pair<Node*,int>> q;
        vector<int> v;
        
        q.push({root,0});
        
        while(q.size()){
            auto t=q.front();
            q.pop();
            
            if(!mp.count(t.second)) mp[t.second]=t.first->data;
            if(t.first->left) q.push({t.first->left,t.second-1});
            if(t.first->right) q.push({t.first->right,t.second+1});
        }
        
        for(auto it:mp) v.push_back(it.second);
        return v;
    }
};

```
