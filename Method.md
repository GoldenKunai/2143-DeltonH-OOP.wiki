#### Method
**Definition:** Is a function within a class that manipulates the member variables and/or allows the user to use a the created structure in a variety of ways.
**Code Example:**
```
void pushFront(int val) {
    Node *temp = new Node(val);
    if (head == NULL) {          //when head equals null
      head = temp;
    } else {                     
      temp->next = head;         //The next two lines:
      head->prev = temp;         //These connect the nodes so we 
      head = temp;               //do not lose the data (stitches together)
    }
    size++;                      //increment count
  }      
```
><img src="https://editor.analyticsvidhya.com/uploads/96981images.png" width=250>
