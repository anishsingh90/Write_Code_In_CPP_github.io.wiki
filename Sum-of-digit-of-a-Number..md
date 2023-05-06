
 #include <iostream>
 using namespace std;
 
 int main(){
 	int n,r,sum;
 	cout << "Enter a number:-"<< endl;
 	cin >> n;
 	while(n!=0){
 		r=n%10;
 		sum=sum+r;
 		n=n/10;
	 }
	 cout << "Sum is " << sum;
	 return 0;
 }



/*
Output
Enter a number:-
3456464
Sum is 32
*/