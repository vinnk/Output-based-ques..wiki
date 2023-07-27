1. class RecursiveFor
{
    public static void main(String[] args)
    {
        int out = 20;
        for (int i = 2; i < 8; i++)
        {
            for (int j = 6; j >= 4; j--)
            {
                if (i == j) continue;
                if (i > j)
                {
                    out += main(i, j);
                }
                else
                {
                    out += main(j, i);
                }
            }
        }
        System.out.println("out = " + out);
    }

    private static int main(int a, int b)
    {
        if (a + b == 0)
        {
            return 1;
        }
        return a + main(a - 1, b);
    }
}

2. class RecursiveFor
{
    public static void main(String[] args)
    {
        int out = 25;
        for (int i = 4; i < 6; i++)
        {
            for (int j = 7; j >= 5; j--)
            {
                if (i == j) continue;
                if (i > j)
                {
                    out += main(i, j);
                }
                else
                {
                    out += main(j, i);
                }
            }
        }
        System.out.println("out = " + out);
    }

    private static int main(int a, int b)
    {
        if (a + b == 0)
        {
            return 2;
        }
        return a + main(a - 1, b);
    }
}

3. import java.util.ArrayList;
import java.util.List;

public class BacktrackingExample {
    public static void backtrack(int n, int k, List<Integer> subset, List<List<Integer>> result) {
        if (subset.size() == k) {
            result.add(new ArrayList<>(subset));
        } else {
            for (int i = 1; i <= n; i++) {
                if (!subset.contains(i)) {
                    subset.add(i);
                    backtrack(n, k, subset, result);
                    subset.remove(subset.size() - 1);
                }
            }
        }
    }

    public static void main(String[] args) {
        int n = 3;
        int k = 1;
        List<List<Integer>> result = new ArrayList<>();
        backtrack(n, k, new ArrayList<>(), result);
        System.out.println(result);
    }
}

4. import java.util.ArrayList;
import java.util.List;

public class BacktrackingExample {
    public static List<String> generateParentheses(int n) {
        List<String> result = new ArrayList<>();
        backtrack(n, n, new StringBuilder(), result);
        return result;
    }

    public static void backtrack(int open, int close, StringBuilder sb, List<String> result) {
        if (open == 0 && close == 0) {
            result.add(sb.toString());
            return;
        }

        if (open > 0) {
            sb.append("(");
            backtrack(open - 1, close, sb, result);
            sb.deleteCharAt(sb.length() - 1);
        }

        if (close > open) {
            sb.append(")");
            backtrack(open, close - 1, sb, result);
            sb.deleteCharAt(sb.length() - 1);
        }
    }

    public static void main(String[] args) {
        int n = 2;
        List<String> result = generateParentheses(n);
        System.out.println(result);
    }
}

5. import java.util.ArrayList;
import java.util.List;

public class BacktrackingExample {
    public static void backtrack(int[] nums, int target, int start, List<Integer> subset, List<List<Integer>> result) {
        if (target == 0) {
            result.add(new ArrayList<>(subset));
        } else if (target < 0) {
            return;
        } else {
            for (int i = start; i < nums.length; i++) {
                subset.add(nums[i]);
                backtrack(nums, target - nums[i], i, subset, result);
                subset.remove(subset.size() - 1);
            }
        }
    }

    public static void main(String[] args) {
        int[] nums = {2, 3, 4, 6, 7, 9};
        int target = 10;
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, target, 0, new ArrayList<>(), result);
        System.out.println(result);
    }
}

6. class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;

    TreeNode(int val) {
        this.val = val;
    }
}

public class Main {
    public static boolean isSymmetric(TreeNode root) {
        if (root == null) {
            return true;
        }

        // Missing code to check if the tree is symmetric (left and right subtrees are mirror images).
       
        // Missing code to return the result (true or false).
    }
}
//return isSymmetric(root.left) || isSymmetric(root.right);

7. class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;

    TreeNode(int val) {
        this.val = val;
    }
}

public class Tree {
    public static int maxPathSum(TreeNode root) {
        // Missing code to find the maximum path sum in the binary tree.

        // Missing code to return the maximum path sum.
    }
}
//return root.val + Math.max(maxPathSum(root.left), maxPathSum(root.right));

8. class ListNode {
    int val;
    ListNode next;

    ListNode(int val) {
        this.val = val;
    }
}

public class LinkedListMissingCodeQuestion1 {
    public static ListNode mergeTwoLists(ListNode l1, ListNode l2) {
        if (l1 == null) {
            return l2;
        }
        if (l2 == null) {
            return l1;
        }

        // Missing code to merge the two sorted linked lists l1 and l2.

        // Missing code to return the merged linked list.
    }
}

9. public class Year
{
    private Node head;
    private static class Node 
    {
        private int value;
        private Node next;
        Node(int value) {
            this.value = value;
        }
    }
    public void addLast(Node node) {
        if (head == null) {
            head = node;
        } else {
            Node temp = head;
            while ([temp.next](http://temp.next/) != null)
                temp = [temp.next](http://temp.next/);
            [temp.next](http://temp.next/) = node;
        }
    }
    public void printLinkedList(Node head) {
        Node temp = head;
        while (temp != null) {
            System.out.format("%d ", temp.value);
            temp = [temp.next](http://temp.next/);
        }
        System.out.println();
    }

    public static Node reverseLLInPairs(Node head) 
    {
        Node current=head;
        Node temp=null;
        Node newHead =null;
        while (current != null && [current.next](http://current.next/) != null) 
        {
            if (temp != null) 
            {
                [temp.next.next](http://temp.next.next/) = [current.next](http://current.next/);
            }
            temp=current.next;     
            [current.next](http://current.next/)=[temp.next](http://temp.next/);
            [temp.next](http://temp.next/)=current;
            if (newHead == null)
                newHead = temp;
            current=current.next;
        }     
        return newHead;
    }

    public static void main(String[] args) {
        Year li = new Year();
    
        Node head=new Node(0);
        li.addLast(head);
        li.addLast(new Node(1));
        li.addLast(new Node(2));
        li.addLast(new Node(3));
        li.addLast(new Node(4));
        li.addLast(new Node(5)); 
        Node result=reverseLLInPairs(head);
        System.out.println("After reversing in pair: ");
        li.printLinkedList(result);
    }
}

10. public static String reverseString(String str) {
        Stack<Character> stack = new Stack<>();
        for (int i = 0; i < str.length(); i++) {
            stack.push(str.charAt(i));
        }
        StringBuilder reversedStr = new StringBuilder();
        while (!stack.isEmpty()) {
            [//Missing](https://missing/) Code
        }

        return reversedStr.toString();
    }
//reversedStr.append(stack.pop());

11. import java.util.LinkedList;
import java.util.Queue;
import java.util.Stack;

public class ReverseQueue {
    public static void reverseQueue(Queue<Integer> queue) {
        Stack<Integer> stack = new Stack<>();

      while (!queue.isEmpty()) {
           stack.push(queue.poll());
        }

        // Your code here

       while (!queue.isEmpty()) {
            System.out.print(queue.poll() + " ");
        }
    }

    public static void main(String[] args) {
        Queue<Integer> queue = new LinkedList<>();
        queue.offer(1);
        queue.offer(2);
        queue.offer(3);

        reverseQueue(queue);
    }
}
//while (!stack.isEmpty()) queue.offer(stack.pop());

11. public static int evaluateReversePolishNotation(String[] tokens) {
        Stack<Integer> stack = new Stack<>();

        for (String token : tokens) {
            if (Character.isDigit(token.charAt(0)) || token.length() > 1) {
                [//Missing](https://missing/) Code 
            } else {
                int operand2 = stack.pop();
                int operand1 = stack.pop();
                switch (token) {
                    case "+":
                        stack.push(operand1 + operand2);
                        break;
                    case "-":
                        stack.push(operand1 - operand2);
                        break;
                    case "*":
                        stack.push(operand1 * operand2);
                        break;
                    case "/":
                        stack.push(operand1 / operand2);
                        break;
                }
            }
        }

        return stack.peek();
    }
//stack.push(Integer.parseInt(token.charAt(0)));

12. import java.util.Stack;

public class StackQues {
    public static int[] findNextGreaterElements(int[] temperatures) {
        int[] result = new int[temperatures.length];
        Stack<Integer> stack = new Stack<>();

        while (!stack.isEmpty() && temperatures[i] > temperatures[stack.peek()]) 
                  {/* Missing code */ }

        return result;
    }
}
//result[stack.pop()] = i - stack.pop();

13. import java.util.Stack;

public class StackQues{
    public static boolean validateStackSequences(int[] pushed, int[] popped) {
        Stack<Integer> stack = new Stack<>();
        int j = 0;

        for (int num : pushed) {
            stack.push(num);

            while (!stack.isEmpty() && stack.peek() == popped[j]) {
                stack.pop();
                j++;
            }
        }

        // Missing code to return true if all elements are popped successfully, otherwise false.
    }
}
//return stack.isEmpty();

14. import java.util.Stack;

public class StackQues{
    public static void sortStack(Stack<Integer> stack) {
        Stack<Integer> tempStack = new Stack<>();

        while (!stack.isEmpty()) {
            int temp = stack.pop();

            // Missing code to move elements from 'stack' to 'tempStack' in sorted order.
        }

        // Missing code to move elements back from 'tempStack' to 'stack'.
    }
}
//while (!stack.isEmpty() && stack.peek() < temp) { tempStack.push(stack.pop()); } stack.push(temp);

15. class ListNode {
    int val;
    ListNode next;

    ListNode(int val) {
        this.val = val;
    }
}

public class LinkedListMissingCodeQuestion1 {
    public static ListNode mergeTwoLists(ListNode l1, ListNode l2) {
        if (l1 == null) {
            return l2;
        }
        if (l2 == null) {
            return l1;
        }

        // Missing code to merge the two sorted linked lists l1 and l2.

        // Missing code to return the merged linked list.
    }
}
//[l1.next](http://l1.next/) = mergeTwoLists([l1.next](http://l1.next/), l2); return l1;

15. static int func(int []arr){
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>((a,b) -> b-a);
        for(int i: arr){
            maxHeap.offer(i);
        }

        while(maxHeap.size()!=1){
            int x1 = maxHeap.poll();
            int x2 = maxHeap.poll();
            int difference = x1 - x2;
            maxHeap.add(difference);
        }
        return maxHeap.poll();
    }

16. Complete the function code to find the index of target element if present in the array
(Indexing starts from 0)

public class SearchInRotatedSortedArray {
    static int search(int[] array, int target) {
        for(int i=0;i<array.length;i++){
            [//MISSING](https://missing/) CODE GOES HERE
            }
        }
        return -1;
}

17. static int func(int arr[]){
        int fix = 5;
        PriorityQueue<Integer> minHeap =new PriorityQueue<>();
        for(int i : arr){
            minHeap.offer(i);
        }
        int ans =5;
        while(minHeap.size()!=1){
            int l1 = minHeap.poll();
            int l2 = minHeap.poll();
            int sum = l1+ l2;
            ans += sum + fix;
            minHeap.offer(sum);
        }
        return ans;
    }

18. Complete the code for heapify the elements
private void heapify(int[] arr, int n, int i) {
        int parent = i; 
        int leftChildIdx = 2 * i + 1;
        int rightChildIdx = 2 * i + 2;
        if (leftChildIdx < n && arr[leftChildIdx] > arr[parent]) {
            parent = leftChildIdx;
        }

      [//MISSING](https://missing/) CODE GOES HERE

        if (largest != i) {
            int temp = arr[i];
            arr[i] = arr[par];
            arr[parent] = temp;
            heapify(arr, n, par);
        }
    }
//if (rightChildIdx < n && arr[rightChildIdx] > arr[parent]) parent = rightChildIdx;

19. 
























