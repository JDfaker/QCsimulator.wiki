## Tensor_Product
![](https://wikimedia.org/api/rest_v1/media/math/render/svg/de771953ffc0e58b285bac45a73490aea3406eb3)

` def tensor_product(self, V, W):`

Loop each row of matrix V

Loop each entry of that row

Use that entry to multiples matrix W and get a new matrix `temp`

Store every `temp` matrix into `R_list` and concatenate them vertically

Store these new "Row matrix" `R_list` into `M_list` them concatenate them horizontally

