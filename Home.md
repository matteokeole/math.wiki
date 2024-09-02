### <samp>vec2</samp>

#### 1.1.1. <samp>begin</samp>

<table>
	<tr>
		<th>
			Overloads
		</th>
<td>

```cpp
typename std::array<T, 2>::iterator begin();
typename std::array<T, 2>::const_iterator begin() const;
```
</td>
	</tr>
	<tr>
		<th>
			Templates
		</th>
<td>

<samp>T</samp> is float
</td>
	<tr>
		<th>
			Description
		</th>
<td>

Return an iterator to the beginning of the vector <mark>component array</mark>.
</td>
	</tr>
</table>

#### 1.1.2. <samp>end</samp>

<table>
	<tr>
		<th>
			Overloads
		</th>
<td>

```cpp
typename std::array<T, 2>::iterator end();
typename std::array<T, 2>::const_iterator end() const;
```
</td>
	</tr>
	<tr>
		<th>
			Templates
		</th>
<td>

<samp>T</samp> is float
</td>
	</tr>
	<tr>
		<th>
			Description
		</th>
<td>

Return an iterator to the end (i.e. the element after the last element) of the vector <mark>component array</mark>.
</td>
	</tr>
</table>