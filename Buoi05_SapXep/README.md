Input / Output

- Input: Một mảng số nguyên `nums`.
- Output: Mảng `nums` sau khi được sắp xếp theo thứ tự tăng dần.

Ví dụ: `[5, 2, 3, 1]` sau khi sắp xếp sẽ thành `[1, 2, 3, 5]`.

2. Xác định giải thuật

sử dụng thuật toán Heap Sort (sắp xếp vun đống).

tạo Max Heap từ mảng ban đầu. Max Heap là dạng cây mà phần tử cha luôn lớn hơn hoặc bằng các phần tử con, vì vậy phần tử lớn nhất sẽ nằm ở đầu mảng.

Sau đó, đổi phần tử đầu tiên với phần tử cuối của phần chưa sắp xếp. Tiếp theo, giảm phần mảng cần xét đi 1 và điều chỉnh lại Max Heap. Cứ lặp lại như vậy cho đến khi mảng được sắp xếp tăng dần.

3. Mã giả
HEAP_SORT(A):
    n = độ dài mảng A

    // Tạo Max Heap
    FOR i từ n / 2 - 1 giảm về 0:
        HEAPIFY(A, n, i)

    // Đưa phần tử lớn nhất về cuối mảng
    FOR i từ n - 1 giảm về 1:
        Đổi chỗ A[0] và A[i]
        HEAPIFY(A, i, 0)

    Trả về A

HEAPIFY(A, n, i):
    Lặp:
        largest = i
        left = 2 * i + 1
        right = 2 * i + 2

        Nếu left < n và A[left] > A[largest]:
            largest = left

        Nếu right < n và A[right] > A[largest]:
            largest = right

        Nếu largest == i:
            Dừng

        Đổi chỗ A[i] và A[largest]
        i = largest
```

4. Demo với mảng 6 phần tử

Mảng ban đầu:

`[5, 2, 8, 1, 3, 7]`

Sau khi tạo Max Heap:

`[8, 3, 7, 1, 2, 5]`

Tiếp theo,lần lượt đưa phần tử lớn nhất về cuối mảng:

| Bước | Mảng sau khi thực hiện |
|---|---|
| Ban đầu | `[5, 2, 8, 1, 3, 7]` |
| Tạo Max Heap | `[8, 3, 7, 1, 2, 5]` |
| Lần 1 | `[7, 3, 5, 1, 2, 8]` |
| Lần 2 | `[5, 3, 2, 1, 7, 8]` |
| Lần 3 | `[3, 1, 2, 5, 7, 8]` |
| Lần 4 | `[2, 1, 3, 5, 7, 8]` |
| Lần 5 | `[1, 2, 3, 5, 7, 8]` |

Kết quả cuối cùng là `[1, 2, 3, 5, 7, 8]`.

5. Mã C# chạy được chương trình

Có thể chạy đoạn code dưới đây bằng chương trình Console C#:

csharp
using System;

class Solution
{
    public int[] SortArray(int[] nums)
    {
        int n = nums.Length;

        // Tao Max Heap
        for (int i = n / 2 - 1; i >= 0; i--)
        {
            Heapify(nums, n, i);
        }

        // Sap xep mang
        for (int i = n - 1; i > 0; i--)
        {
            int temp = nums[0];
            nums[0] = nums[i];
            nums[i] = temp;

            Heapify(nums, i, 0);
        }

        return nums;
    }

    private void Heapify(int[] nums, int n, int i)
    {
        while (true)
        {
            int largest = i;
            int left = 2 * i + 1;
            int right = 2 * i + 2;

            if (left < n && nums[left] > nums[largest])
            {
                largest = left;
            }

            if (right < n && nums[right] > nums[largest])
            {
                largest = right;
            }

            if (largest == i)
            {
                break;
            }

            int temp = nums[i];
            nums[i] = nums[largest];
            nums[largest] = temp;

            i = largest;
        }
    }
}

class Program
{
    static void Main()
    {
        int[] nums = { 5, 2, 8, 1, 3, 7 };

        Solution solution = new Solution();
        int[] result = solution.SortArray(nums);

        Console.WriteLine("Mang sau khi sap xep:");
        Console.WriteLine("[" + string.Join(", ", result) + "]");
    }
}
```

Kết quả khi chạy:

Mang sau khi sap xep:
[1, 2, 3, 5, 7, 8]
