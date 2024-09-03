### Todo

- [ ] Review title sizes
- [ ] Review table column names
- [ ] Review highlighted text
- [ ] Review line spacing

***

### 1. <samp>vec2</samp>

#### 1.1. <samp>vec2</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
vec2(T x, T y);
vec2(const vec2&);
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Initialize a <samp>vec2</samp> object.
</td>
</tr>
</table>

#### 1.2. <samp>length</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
float length() const;
```
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return the length of the vector.
</td>
</tr>
</table>

#### 1.3. <samp>dot</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
float dot(const vec2<T>&) const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return the dot product of the vector <mark>with another vector</mark>.
</td>
</tr>
</table>

#### 1.4. <samp>operator =</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
vec2<T>& operator =(const vec2<T>&);
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Assigns <mark>the provided components</mark> to the vector.
</td>
</tr>
</table>

#### 1.5. <samp>operator []</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
T& operator [](unsigned int index);
const T operator [](unsigned int index) const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return <mark>the value of the component at the provided index</mark>.

<samp>index</samp> $\in [0, 2[$.
</td>
</tr>
</table>

#### 1.6. <samp>begin</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
typename std::array<T, 2>::iterator begin();
typename std::array<T, 2>::const_iterator begin() const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return an iterator to the beginning of the vector <mark>component array</mark>.
</td>
</tr>
</table>

#### 1.7. <samp>end</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
typename std::array<T, 2>::iterator end();
typename std::array<T, 2>::const_iterator end() const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return an iterator to the end (i.e. the element after the last element) of the vector <mark>component array</mark>.
</td>
</tr>
</table>

#### 1.8. Friend <samp>operator <<</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
friend std::ostream& operator <<(std::ostream&, const vec2<T>&);
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return an string representation of the vector.
</td>
</tr>
</table>

### 2. <samp>vec3</samp>

#### 2.1. <samp>vec3</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
vec3(T x, T y, T z);
vec3(const vec3&);
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Initialize a <samp>vec3</samp> object.
</td>
</tr>
</table>

#### 2.2. <samp>length</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
float length() const;
```
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return the length of the vector.
</td>
</tr>
</table>

#### 2.3. <samp>dot</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
float dot(const vec3<T>&) const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return the dot product of the vector <mark>with another vector</mark>.
</td>
</tr>
</table>

#### 2.4. <samp>operator =</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
vec3<T>& operator =(const vec3<T>&);
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Assigns <mark>the provided components</mark> to the vector.
</td>
</tr>
</table>

#### 2.5. <samp>operator []</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
T& operator [](unsigned int index);
const T operator [](unsigned int index) const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return <mark>the value of the component at the provided index</mark>.

<samp>index</samp> $\in [0, 3[$.
</td>
</tr>
</table>

#### 2.6. <samp>begin</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
typename std::array<T, 3>::iterator begin();
typename std::array<T, 3>::const_iterator begin() const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return an iterator to the beginning of the vector <mark>component array</mark>.
</td>
</tr>
</table>

#### 2.7. <samp>end</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
typename std::array<T, 3>::iterator end();
typename std::array<T, 3>::const_iterator end() const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return an iterator to the end (i.e. the element after the last element) of the vector <mark>component array</mark>.
</td>
</tr>
</table>

#### 2.8. Friend <samp>operator <<</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
friend std::ostream& operator <<(std::ostream&, const vec3<T>&);
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return an string representation of the vector.
</td>
</tr>
</table>

### 3. <samp>vec4</samp>

#### 3.1. <samp>vec4</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
vec4(T x, T y, T z, T w);
vec4(const vec4&);
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Initialize a <samp>vec4</samp> object.
</td>
</tr>
</table>

#### 3.2. <samp>length</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
float length() const;
```
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return the length of the vector.
</td>
</tr>
</table>

#### 3.3. <samp>dot</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
float dot(const vec4<T>&) const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return the dot product of the vector <mark>with another vector</mark>.
</td>
</tr>
</table>

#### 3.4. <samp>operator =</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
vec4<T>& operator =(const vec4<T>&);
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Assigns <mark>the provided components</mark> to the vector.
</td>
</tr>
</table>

#### 3.5. <samp>operator []</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
T& operator [](unsigned int index);
const T operator [](unsigned int index) const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return <mark>the value of the component at the provided index</mark>.

<samp>index</samp> $\in [0, 4[$.
</td>
</tr>
</table>

#### 3.6. <samp>begin</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
typename std::array<T, 4>::iterator begin();
typename std::array<T, 4>::const_iterator begin() const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return an iterator to the beginning of the vector <mark>component array</mark>.
</td>
</tr>
</table>

#### 3.7. <samp>end</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
typename std::array<T, 4>::iterator end();
typename std::array<T, 4>::const_iterator end() const;
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return an iterator to the end (i.e. the element after the last element) of the vector <mark>component array</mark>.
</td>
</tr>
</table>

#### 3.8. Friend <samp>operator <<</samp>

<table>
<tr>
<th>Overloads</th>
<td>

```cpp
friend std::ostream& operator <<(std::ostream&, const vec4<T>&);
```
</td>
</tr>
<tr>
<th>Templates</th>
<td>

<samp>T</samp> is float
</td>
</tr>
<tr>
<th>Description</th>
<td>

Return an string representation of the vector.
</td>
</tr>
</table>