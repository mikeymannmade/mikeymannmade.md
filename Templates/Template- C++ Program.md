

```c++
/***********************************|***********************************/
```

```cpp
/***********************************************************************
Author
  Mikey Mann
Project
  make comment bar headers with a consistant style
Date
  08-FEB-25
Description
  description
Revisions
  0.1 - Initial submission
***********************************************************************/
#include <iostream>
#include <iomanip>
#include <cmath>
#include <cstdlib>
#include <cstring>
using namespace std;

// Constants
const int MAX = 100;

// Structs


// Prototypes
void welcome();
void description();

/****************************Main  Function****************************/
int main() {

  welcome(); 
  
return 0;
}

/******************************Functions******************************/

/* Weclome
 * This function greets the user
 * 
 * @param   specify parameters if any, include data type and any special conditions
 * @return  describe the value the function returns, including its type
 */
void welcome() {
  cout << endl << endl;
  cout << "Welcome" << endl;
  description();
}

/* Description
 * This function describes the program to the user
 * 
 * @param   specify parameters if any, include data type and any special conditions
 * @return  describe the value the function returns, including its type
 */
void description() {

```


```cpp
/***********************************************************************
Author
  Mikey Mann
Project
  make comment bar headers with a consistant style
Date
  08-FEB-25
Description
  description
Revisions
  0.1 - Initial submission
***********************************************************************/
#include <iostream>
#include <iomanip>
#include <cmath>
#include <cstdlib>
#include <cstring>
using namespace std;

// Constants
const int MAX = 100;

// Structs


// Prototypes
void welcome();
void description();
void getString(const char prompt[], char field[]);

/****************************Main  Function****************************/
int main() {
    char headerName[MAX];
    int j = 0;
    char temp[MAX];
    bool oddLen = false;

  welcome(); 
  getString("\nEnter comment header: ", headerName);
  //cout << endl << "Debug1" << headerName << endl;
  
  if (strlen(headerName) % 2 == 1) {
    oddLen = true;
  }
  //cout << endl << "Debug2" << headerName << endl;
  
  for (int i = 0; i < strlen(headerName); i++) {
      
    temp[j] = headerName[i];
    if (oddLen == true && temp[j] == ' ') {
      temp[++j] = ' ';
      oddLen = false;
    }
    //cout << "Letter Debug: " << headerName[i] << ' '
        // << temp[j] << endl;
    j++;
    temp[j] = '\0';
  }
  strncpy(headerName, temp, MAX);
  //cout << endl << "Debug3" << headerName << endl;
  int numAsteriscs = 70 - strlen(headerName);
  if (oddLen == false) {
    cout << '/';
    for (int i = 0; i < (numAsteriscs / 2); i++) {
      cout << '*';
    }
    cout << headerName;
    for (int i = 0; i < (numAsteriscs / 2); i++) {
      cout << '*';
    }
    cout << '/' << endl;;
  }
  else if (oddLen == true) {
    cout << '/';
    for (int i = 0; i < (numAsteriscs / 2); i++) {
      cout << '*';
    }
    cout << headerName;
    for (int i = 0; i < (numAsteriscs / 2) + 1; i++) {
      cout << '*';
    }
    cout << '/' << endl;;
  }

return 0;
}

/*******************************Functions******************************/

/* Weclome
 * This function greets the user
 * 
 * @param   specify parameters if any, include data type and any 
 * special conditions
 *
 * @return  describe the value the function returns, including its type
 */
void welcome() {
  cout << endl << endl;
  cout << "Welcome" << endl;
  description();
}

/* Description
 * This function describes the program to the user
 * 
 * @param   specify parameters if any, include data type and any 
 * special conditions
 * 
 * @return  describe the value the function returns, including its type
 */
void description() {
  cout << "Leave input empty to STOP." << endl;
}

/* Description
 * This function describes the program to the user
 * 
 * @param   specify parameters if any, include data type and any 
 * special conditions
 * 
 * @return  describe the value the function returns, including its type
 */
void printMenu() {
  
  cout << '|';
  for (int i = 0; i < 33; i++) {
    cout << '='
  }
  cout << ;
  cout << '|';
}

/* Description
 * This function describes the program to the user
 * 
 * @param   specify parameters if any, include data type and any 
 * special conditions
 * 
 * @return  describe the value the function returns, including its type
 */
void getMenuChoice() {

}

/* Get String
 * This function takes a string and converts it into a char array
 * 
 * @param   specify parameters if any, include data type and any 
 * special conditions
 *  
 * @return  describe the value the function returns, including its type
 */
void getString(const char prompt[], char field[]) {
  cout << prompt;
  cin.getline(field, MAX);
}
```

/* Function Title
 *      Describe the functions properties
 * @param  
 *      specify parameters if any, include data type and any special conditions
 * @return
 *      what is the returning variable
 */  