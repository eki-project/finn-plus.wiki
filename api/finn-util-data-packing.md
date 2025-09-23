# 📦 finn.util.data\_packing

---

<a id="finn.util.data_packing.array2hexstring"></a>

#### array2hexstring

```python
def array2hexstring(array, dtype, pad_to_nbits, prefix="0x", reverse=False)
```

Pack given one-dimensional NumPy array with FINN DataType dtype into a hex
string.
Any BIPOLAR values will be converted to a single bit with a 0 representing
-1.
pad_to_nbits is used to prepend leading zeros to ensure packed strings of
fixed width. The minimum value for pad_to_nbits is 4, since a single hex
digit is four bits. reverse can be used to reverse the array prior to
packing.

**Examples**:

  
  array2hexstring([1, 1, 1, 0], DataType["BINARY"], 4) = "0xe"
  
  array2hexstring([1, 1, 1, 0], DataType["BINARY"], 8) = "0x0e"
  
  array2hexstring([1, 1, 0, 1], DataType["BINARY"], 4, reverse=True) = "0xb"
  
  array2hexstring([1, 1, 1, 0], DataType["BINARY"], 8, reverse=True) = "0x07"

<a id="finn.util.data_packing.hexstring2npbytearray"></a>

#### hexstring2npbytearray

```python
def hexstring2npbytearray(hexstring, remove_prefix="0x")
```

Convert a hex string into a NumPy array of dtype uint8.

**Example**:

  
  hexstring2npbytearray("0f01") = array([15,  1], dtype=uint8)

<a id="finn.util.data_packing.npbytearray2hexstring"></a>

#### npbytearray2hexstring

```python
def npbytearray2hexstring(npbytearray, prefix="0x")
```

Convert a NumPy array of uint8 dtype into a hex string.

**Example**:

  
  npbytearray2hexstring(array([15,  1], dtype=uint8)) = "0x0f01"

<a id="finn.util.data_packing.pack_innermost_dim_as_hex_string"></a>

#### pack\_innermost\_dim\_as\_hex\_string

```python
def pack_innermost_dim_as_hex_string(ndarray,
                                     dtype,
                                     pad_to_nbits,
                                     reverse_inner=False,
                                     prefix="0x")
```

Pack the innermost dimension of the given numpy ndarray into hex
strings using array2hexstring.

**Examples**:

  
  A = [[1, 1, 1, 0], [0, 1, 1, 0]]
  
  eA = ["0e", "06"]
  
  pack_innermost_dim_as_hex_string(A, DataType["BINARY"], 8) == eA
  
  B = [[[3, 3], [3, 3]], [[1, 3], [3, 1]]]
  
  eB = [[ "0f", "0f"], ["07", "0d"]]
  
  pack_innermost_dim_as_hex_string(B, DataType["UINT2"], 8) == eB

<a id="finn.util.data_packing.unpack_innermost_dim_from_hex_string"></a>

#### unpack\_innermost\_dim\_from\_hex\_string

```python
def unpack_innermost_dim_from_hex_string(ndarray,
                                         dtype,
                                         out_shape,
                                         packedBits,
                                         reverse_inner=False)
```

Convert a NumPy array of hex strings into a FINN NumPy array by unpacking
the hex strings into the specified data type. out_shape can be specified
such that any padding in the packing dimension is removed. If reverse_inner
is set, the innermost unpacked dimension will be reversed.

<a id="finn.util.data_packing.numpy_to_hls_code"></a>

#### numpy\_to\_hls\_code

```python
def numpy_to_hls_code(ndarray,
                      dtype,
                      hls_var_name,
                      pack_innermost_dim=True,
                      no_decl=False)
```

Return C++ code representation of a numpy ndarray with FINN DataType
dtype, using hls_var_name as the resulting C++ variable name. If
pack_innermost_dim is specified, the innermost dimension of the ndarray
will be packed into a hex string using array2hexstring. If no_decl is
set to True, no variable name and type will be generated as part of the
emitted string.

<a id="finn.util.data_packing.npy_to_rtlsim_input"></a>

#### npy\_to\_rtlsim\_input

```python
def npy_to_rtlsim_input(input_file,
                        input_dtype,
                        pad_to_nbits,
                        reverse_inner=True)
```

Convert the multidimensional NumPy array of integers (stored as floats)
from input_file into a flattened sequence of Python arbitrary-precision
integers, packing the innermost dimension. See
finn.util.basic.pack_innermost_dim_as_hex_string() for more info on how the
packing works. If reverse_inner is set, the innermost dimension will be
reversed prior to packing.

<a id="finn.util.data_packing.rtlsim_output_to_npy"></a>

#### rtlsim\_output\_to\_npy

```python
def rtlsim_output_to_npy(output,
                         path,
                         dtype,
                         shape,
                         packedBits,
                         targetBits,
                         reverse_inner=True)
```

Convert a flattened sequence of Python arbitrary-precision integers
output into a NumPy array, saved as npy file at path. Each arbitrary-precision
integer is assumed to be a packed array of targetBits-bit elements, which
will be unpacked as the innermost dimension of the NumPy array. If path is
not None it will also be saved as a npy file.

<a id="finn.util.data_packing.finnpy_to_packed_bytearray"></a>

#### finnpy\_to\_packed\_bytearray

```python
def finnpy_to_packed_bytearray(ndarray,
                               dtype,
                               reverse_inner=False,
                               reverse_endian=False,
                               fast_mode=False)
```

Given a numpy ndarray with FINN DataType dtype, pack the innermost
dimension and return the packed representation as an ndarray of uint8.
The packed innermost dimension will be padded to the nearest multiple
of 8 bits. The returned ndarray has the same number of dimensions as the
input.

If fast_mode is enabled, will attempt to use shortcuts  to save
on runtime for certain cases:
* 8-bit ndarray -> 8-bit
* ndarray -> 1-bit and total bits % 8 == 0
This mode is currently not well-tested, use at your own risk!

<a id="finn.util.data_packing.packed_bytearray_to_finnpy"></a>

#### packed\_bytearray\_to\_finnpy

```python
def packed_bytearray_to_finnpy(packed_bytearray,
                               dtype,
                               output_shape=None,
                               reverse_inner=False,
                               reverse_endian=False,
                               fast_mode=False)
```

Given a packed numpy uint8 ndarray, unpack it into a FINN array of
given DataType.

output_shape can be specified to remove padding from the
packed dimension, or set to None to be inferred from the input.

If fast_mode is enabled, will attempt to use shortcuts (casting) to save
on runtime for certain cases.
This mode is currently not well-tested, use at your own risk.

<a id="finn.util.data_packing.to_external_tensor"></a>

#### to\_external\_tensor

```python
def to_external_tensor(init, w_dtype)
```

Return an appropriately formatted and packed numpy byte array for given
external parameter tensor.

<a id="finn.util.create"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*