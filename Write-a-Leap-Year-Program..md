
/*
Method Ist
Divisible by
(1). 400 100 4 = Yes use "if"
(2). !400 100 4 =No use "else if"
(3). !400 !100 4 = Yes
*/

#include <iostream>
using namespace std;

int main(){
    int year;
    cout << "Enter a year:" << endl;
    cin >> year;
    if(year%400==0 && year%100==0 && year%4==0){
        cout << "Leap Year"<< endl;
    }
    else if(year%400!=0 && year%100==0 && year%4==0){
        cout << "Not a Leap Year" << endl;
    }
    else if(year%400!=0 && year%100!=0 && year%4==0){
        cout << "Leap Year"<< endl;
    }
    else{
        cout << "Not a Leap Year" << endl;
    }
    return 0;
}