/*Armstrong Number.
   153=1(1^3)+125(5^3)+27(3^3)=153
   */
#include <iostream>
using namespace std;

int main(){
	int n,r,sum=0,t;
	cout << "Enter a number :"<< endl;
	cin >> n;
	t=n;
	while(n!=0){
		r=n%10;
		sum=sum+r*r*r;
		n=n/10;
	}
	if(t==sum1){
		cout << "Armstrong Number"<<endl;
	}
	else{
		cout << "Not a Armstrong Number"<<endl;
	}
	return 0;
}

/*
Output
Enter a number :
153
Armstrong Number
*/