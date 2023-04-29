#### Friends

**Definition:** Is put on a function that allows the method to access private and protected data members. 

**Code Example:**
```
  friend ofstream &operator<<(ofstream &os, const MyVector &rhs) {
    Node *temp = rhs.head;// temp pointer copies head
    os << "[";
    while (temp) {        // this loops until temp is NULL
                          // same as `while(temp != NULL)`
      os << temp->data;   // print data from Node
      if (temp->next) {
        os << ",";
      }
      temp = temp->next;  // move to next Node
    }
    os << "]" << endl;
    return os;
  }
```


><img src="https://media.geeksforgeeks.org/wp-content/uploads/20220802105339/FriendFunctioninC-660x328.png" width=250>
