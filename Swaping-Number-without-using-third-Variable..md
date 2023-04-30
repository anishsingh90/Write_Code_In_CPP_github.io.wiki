
#include <iostream>
using namespace std;

int main(){
	int a,b;
	cout << "Enter the value of a=";
	cin >> a;
	cout << "Enter the value of b=";
	cin >> b;
	a=a+b; // 10 + 20 =30
	b=a-b; // 30-20=10
	a=a-b; // 30-10 =20
	
	cout << "Swaping of two numbers = " << "a =" << a << " " << "b =" << b ;
	return 0;
}