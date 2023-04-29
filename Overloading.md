#### Overloading
**Definition:** Is a form of polymorphism, it overrides the meaning of an operator. 
**Code Example:**
```
void operator=(const MyVector &rhs) {
    if (&rhs == this)
      return;

    if (head) {
      this->deleteV();
    }
    Node *travel = rhs.head;
    while (travel) {
      this->pushRear(travel->data);
      travel = travel->next;
    }
  }
  ```
><img src="https://1.bp.blogspot.com/-n--bPpsfELg/Vc89zk-7vJI/AAAAAAAADlI/VgDvSFWc6NE/s400/Difference%2Bbetween%2Bmethod%2Boverloading%2Band%2Boverriding%2Bin%2BJava.gif" width=250>