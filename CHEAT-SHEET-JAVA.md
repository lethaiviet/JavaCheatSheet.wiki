## Init array
<table>
<tr style='color:red'>
    <td> No</td>
    <td> Description</td>
    <td> Example</td>
</tr>

<tr>
    <td> 01</td>
    <td> Initialize by loop-based</td>
    <td>

```java
int[] arr = new int[10];
for (int i = 0; i < 10; i++) {
    arr[i] = i;
}
```
</td>
</tr>

<tr>
    <td> 02</td>
    <td> Initialize at the time declaration</td>
    <td>

```java
int[] arr = new int[]{1, 2, 3, 4};
```
Or
```java
int[] arr = {1, 2, 3, 4};
```
</td>
</tr>

<tr>
    <td> 03</td>
    <td> Init whole array with default value </td>
    <td>

```java
int[] arr = new int[10];
Arrays.fill(arr, 9);
```
</td>
</tr>

</table>