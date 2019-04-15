These are just technical exercises; I'm eagerly waiting for concepts to appear in C++20, sometime SFINAE is brutal.  

**[Printing Integers](https://github.com/mihelem/explang/blob/master/C%2B%2B/NumberToDigits/blocks.cpp)**

**Sum of Powers:**
```C++
#include <iostream>
#include <type_traits>

template <int n>
std::enable_if_t<n==0, int> power(int i){
	return 1;
}

template <int n>
std::enable_if_t<(n>0), int> power(int i){
	return power<n-1>(i)*i;
}

template <typename T>
inline T sum(T t){
	return t;
}

template <typename T>
inline T sum(){
	return 0;
}

template <typename T, typename ...Ts>
T sum(T t, Ts... ts){
	return t+sum(ts...);
}

template <int n, typename ...Args>
int f(Args... args){
	return sum(power<n>(args)...);
}

int main(){
	std::cout << f<4>(1, 2, 3) << std::endl;
	return 0;
}
```


**Checking couple-coprimality in a set of _n_ numbers:**  
```C++
#include <iostream>
#include <cassert>

template <class INT>
int gcd( INT a, INT b ){
	assert(a>=b);
	if( b==0 )
	return a;
	return gcd(b, a%=b);
}
template <typename T>
bool coprime(T a,T b ){
	std::cout << "COPRIMALITY of ";
	std::cout << a << ' ' << b << "\n";
	if( a<b )
		std::swap(a, b);
	if( b==0 )
		return a==1;
	return gcd( b, a%b )==1;
}
template <typename T>
bool coprime(T a){
	return true;
}

template <typename T, typename ...Ts>
bool coprime(T a, T b, T c, Ts... pack){
	std::cout << __PRETTY_FUNCTION__ << '\n';
	return coprime(a, b) && coprime(a, c, pack...) && coprime(b, c, pack...);
} 

int main(){
	std::cout<< coprime( 2, 5, 3, 4, 5, 6)<<std::endl;

	return 0;
}
```  

**Simple implementation of _tuple_:**  
```C++
#include <type_traits>
#include <iostream>

template <typename... pack>
struct tuple{};

template <typename T, typename ...pack>
struct tuple<T, pack...>: tuple<pack...>{
	tuple(T t, pack... p): val(t), tuple<pack...>(p...){}
	T val;
};

template <int n, typename ...Ts>
struct elem_type_holder;

template <typename T, typename ...Ts>
struct elem_type_holder<0, tuple<T, Ts...>>{
	typedef T type;
};

template <int n, typename T, typename ...Ts>
struct elem_type_holder<n, tuple<T, Ts...>>{
	typedef typename elem_type_holder<n-1, tuple<Ts...>>::type type;
};

template <int n, typename T, typename ...Ts>
std::enable_if_t<(n>0), typename elem_type_holder<n, tuple<T, Ts...>>::type&> get(tuple<T, Ts...>& t){
	tuple<Ts...>& tuple_ref=t;
	return get<n-1>(tuple_ref);
}

template <int n, typename T, typename ...Ts>
std::enable_if_t<n==0, typename elem_type_holder<n, tuple<T, Ts...>>::type&> get(tuple<T, Ts...>& t){
	return t.val;
}

template <typename T>
void print(std::ostream& out, const tuple<T>& t){
	out << t.val << '\n';
}
template <typename T, typename ...Ts>
void print(std::ostream& out, const tuple<T, Ts...>& t){
	out << t.val << ' ';
	print(out, static_cast<tuple<Ts...>>(t));
}

int main(){
	typedef const char cc;
	typedef unsigned int uint;
	tuple<cc*, int, cc*, float, cc*, uint, cc*, cc*> OPS("tt", 1, "ru", 3.141592, "O ", 1e9, "FBI", "CIA");

	std::cout <<get<7>(OPS)<<get<4>(OPS)<<get<6>(OPS)[1]<<get<2>(OPS)<<get<0>(OPS)<<get<4>(OPS)<< std::endl;

	return 0;
}
```