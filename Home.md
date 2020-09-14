Welcome to the algorithm wiki!
# 1.给定一个经过编码的字符串，返回它解码后的字符串。
`class Solution {`
`public:`
    `string decodeString(string s) {`
        `string res="";`
        `stack<int> nums;`
        `stack<string> strs;`
        `int num=0,len=s.size();`
        `for(int i=0;i<len;i++){`
            `if(s[i]>='0' && s[i]<='9'){`
                `num=num*10+s[i]-'0';`
            `}else if((s[i]>='a'&&s[i]<='z')||(s[i]>='A' && s[i]<='Z')){`
                `res+=s[i];`
            `}else if(s[i]=='['){`
                `nums.push(num);`
                `num=0;`
                `strs.push(res);`
                `res="";`
            `}else{`
                `int times=nums.top();`
                `nums.pop();`
                `for(int j=0;j<times;j++){`
                    `strs.top()+=res;`
                `}`
                `res=strs.top();`
                `strs.pop();`
            `}`
        `}`
        `return res;`
    `}`
`};`
`/**分治法 注意index需要传指针`
`class Solution {`
`public:`
    `string decodeString(string s) {`
        `int index=0;`
        `return analysis(s,index);`
    `}`

    `string analysis(string s,int& index){`
        `string res;`
        `int num=0;`
        `string temp;`
        `while(index<s.size()){`
            `if(s[index]<='9' && s[index]>='0'){`
                `num=num*10+s[index]-'0';`
            `}else if(s[index]=='['){`
                `temp=analysis(s,++index);`
                `while(num-->0){`
                    `res+=temp;`
                `}`
                `num=0;`
            `}else if(s[index]==']') break;`
            `else res+=s[index];`
            `index++;`
        `}`
        `return res;`
    `}`
`};`
`/**problem`
`string decodeString(string s) {`
        `if(s.size()==0){`
            `return "";`
        `}`
        `stack<char> res;`
        `for(int i=0;i<s.size();i++){`
            `if(s[i]!=']'){`
                `res.push(s[i]);`
            `}else{`
                `string str_rep;`
                `char tmp=res.top();`
                `string s_tmp;`
                `s_tmp.push_back(tmp);`
                `res.pop();`
                `while(res.size()>0 && tmp!='['){`
                    `str_rep=s_tmp+str_rep;`
                    `tmp=res.top();`
                    `s_tmp.clear();`
                    `s_tmp.push_back(tmp);`
                    `res.pop();`
                `}`
                `string num_rep;`
                `tmp=res.top();`
                `s_tmp.clear();`
                `s_tmp.push_back(tmp);`
                `while(tmp>='0' && tmp<='9'){`
                    `num_rep=s_tmp+num_rep;`
                    `res.pop();`
                    `tmp=res.top();`
                    `s_tmp.clear();`
                    `s_tmp.push_back(tmp);`
                `}`
                `int num=atoi(num_rep.c_str());`
                `for(int j=0;j<num;j++){`
                    `for(int k=0;k<str_rep.size();k++){`
                        `res.push(str_rep[k]);`
                    `}`
                `}`
            `}`
        `}`
        `string out;`
        `char tmp;`
        `while(res.size()!=0){`
            `tmp=res.top();`
            `res.pop();`
            `out=tmp+out;`
        `}`
        `return out;`
        
    `}`
`*/`
# 给定一个二叉树，返回它的中序遍历。
`/**`
 `* Definition for a binary tree node.`
 `* struct TreeNode {`
 `*     int val;`
 `*     TreeNode *left;`
 `*     TreeNode *right;`
 `*     TreeNode(int x) : val(x), left(NULL), right(NULL) {}`
 `* };`
 `*/`
`class Solution {`
`public:`
    `vector<int> inorderTraversal(TreeNode* root) {`
        `vector<int> res;`
        `if(root==NULL){`
            `return res;`
        `}`
        `stack<TreeNode*> sta;`
        `while(sta.size()>0 || root!=NULL){`
            `while(root!=NULL){`
                `sta.push(root);`
                `root=root->left;`
            `}`
            `TreeNode* tmp=sta.top();`
            `sta.pop();`
            `res.push_back(tmp->val);`
           
            `root=tmp->right;`
            
        `}`
        `return res;`
    `}`
`};`
# 岛屿数量
`class Solution {`
`public:`
    `int numIslands(vector<vector<char>>& grid) {`
        `int nr = grid.size();`
        `if (!nr) return 0;`
        `int h=grid.size(),w=grid[0].size();`
        `vector<vector<int>> isVisit;`
        `int count=0;`
        `for(int i=0;i<h;i++){`
            `for(int j=0;j<w;j++){`
                `if(grid[i][j]=='1' && dfs(grid,i,j)>=1){`
                    `count++;`
                `}`
            `}`
        `}`
        `return count;`
    `}`
    `int dfs(vector<vector<char> >&grid,int i,int j){`
        `if(i<0 || i>=grid.size()||j<0||j>=grid[0].size()){`
            `return 0;`
        `}`
        `if(grid[i][j]=='1'){`
            `grid[i][j]='0';`
            `return dfs(grid,i-1,j)+dfs(grid,i+1,j)+dfs(grid,i,j-1)+dfs(grid,i,j+1)+1;`
        `}`
        `return 0;`
    `}`
`};`
`class Solution {`
`public:`
    `int numIslands(vector<vector<char>>& grid) {`
        `int nr = grid.size();`
        `if (!nr) return 0;`
        `int h=grid.size(),w=grid[0].size();`
        `int count=0;`
        `for(int i=0;i<h;i++){`
            `for(int j=0;j<w;j++){`
                `if(grid[i][j]=='1' ){`
                    `count++;`
                    `dfs(grid,i,j);`
                `}`
            `}`
        `}`
        `return count;`
    `}`
    `void dfs(vector<vector<char> >&grid,int i,int j){`
        `grid[i][j]='0';`
        `int h=grid.size(),w=grid[0].size();`
        `if(i-1>=0 && grid[i-1][j]=='1') dfs(grid,i-1,j);`
        `if(i+1<h && grid[i+1][j]=='1') dfs(grid,i+1,j);`
        `if(j-1>=0 && grid[i][j-1]=='1') dfs(grid,i,j-1);`
        `if(j+1<w && grid[i][j+1]=='1') dfs(grid,i,j+1);`
    `}`
`};`
# 用队列实现栈
`class MyQueue {`
`public:`
    `stack<int> stIn;`
    `stack<int> stOut;`
    `/** Initialize your data structure here. */`
    `MyQueue() {`

    `}`
    `/** Push element x to the back of queue. */`
    `void push(int x) {`
        `stIn.push(x);`
    `}`

    `/** Removes the element from in front of queue and returns that element. */`
    `int pop() {`
        `// 只有当stOut为空的时候，再从stIn里导入数据（导入stIn全部数据）`
        `if (stOut.empty()) {`
            `// 从stIn导入数据直到stIn为空`
            `while(!stIn.empty()) {`
                `stOut.push(stIn.top());`
                `stIn.pop();`
            `}`
        `}`
        `int result = stOut.top();`
        `stOut.pop();`
        `return result;`
    `}`

    `/** Get the front element. */`
    `int peek() {`
        `int res = this->pop(); // 直接使用已有的pop函数`
        `stOut.push(res); // 因为pop函数弹出了元素res，所以再添加回去`
        `return res;`
    `}`

    `/** Returns whether the queue is empty. */`
    `bool empty() {`
        `return stIn.empty() && stOut.empty();`
    `}`
`};`

# 柱状矩形
时间复杂度：O(N),空间复杂度：O(N)
`class Solution {`
`public:`
    `int largestRectangleArea(vector<int>& heights) {`
        `stack<int>s;`
        `int left[heights.size()],right[heights.size()];`
        `for(int i=0;i<heights.size();i++){`
            `while(!s.empty()&& heights[s.top()]>=heights[i]){`
                `s.pop();`
            `}`
            `left[i]=s.empty()?-1:s.top();`
            `s.push(i);`
        `}`
        `// stack<int> ().swap(s);`
        `s=stack<int>();`
        `for(int i=heights.size()-1;i>=0;i--){`
            `while(!s.empty()&&heights[s.top()]>=heights[i]){`
                `s.pop();`
            `}`
            `right[i]=s.empty()? heights.size():s.top();`
            `s.push(i);`
        `}`
        `int res=0;`
        `for(int i=0;i<heights.size();i++){`
            `res=max(res,heights[i]*(right[i]-left[i]-1));`
        `}`
        `return res;`
    `}`
    
`};`

单调栈+常数优化

`class Solution {`
`public:`
    `int largestRectangleArea(vector<int>& heights) {`
        `stack<int>s;`
        `int n=heights.size();`
        `// int left[heights.size()],right[heights.size()];`
        `vector<int> left(n),right(n,n);`
        `for(int i=0;i<heights.size();i++){`
            `while(!s.empty()&& heights[s.top()]>=heights[i]){`
                `right[s.top()]=i;`
                `s.pop();`
            `}`
            `left[i]=s.empty()?-1:s.top();`
            `s.push(i);`
        `}`
        `int res=0;`
        `for(int i=0;i<heights.size();i++){`
            `res=max(res,heights[i]*(right[i]-left[i]-1));`
        `}`
        `return res;`
    `}`
    
`};`

# 克隆图 
DFS  
`class Solution {`
`public:`
    `Node* cloneGraph(Node* node) {`
        `map<Node*,Node*> lookup;`
        `return dfs(node,lookup);`
    `}`
    `Node* dfs(Node* node,map<Node*,Node*> &lookup){`
        `if(node==NULL){`
            `return NULL;`
        `}`
       
        `if(lookup.find(node)!=lookup.end()){`
           `return lookup[node];`
        `}`
        `Node* clone=new Node(node->val);`
        
        `lookup[node]=clone;`
        `for(Node* no:node->neighbors){`
            `clone->neighbors.push_back( dfs(no,lookup));`
        `}`
        `return clone;`
    `}`
`};`

BFS
`class Solution {`
`public:`
    `Node* cloneGraph(Node* node) {`
        `if(node==NULL){`
            `return node;`
        `}`
        `map<Node*,Node*> lookup;`
        `queue<Node*> q;`
        `q.push(node);`
        `Node* clone=new Node(node->val);`
        `lookup[node]=clone;`
        `while(!q.empty()){`
            `Node* front=q.front();`
            `q.pop();`
            `for(Node* no:front->neighbors){`
                `if(lookup.find(no)==lookup.end()){`
                    `lookup[no]=new Node(no->val);`
                    `q.push(no);`
                `}`
                `lookup[front]->neighbors.push_back(lookup[no]);`
            `}`
        `}`
        `return clone;`
    `}`
    
`};`
