//add all the number till
#include <bits/stdc++.h>
using namespace std;

int Sum(int n){
	if(n==1){
		return 1;
	}
	
	int prevSum = Sum(n-1);
	return n*prevSum;
}

int main(){
	int n;
	cout <<"Enter the number: ";
	cin >> n;
	
	cout << Sum(n);
	
	return 0;
}

/*
Enter the number: 5
120
*/