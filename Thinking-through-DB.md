- User clocks in. We update isClockedIn value on user object?
- Creates a new shift with a timeIn value.
- When user clocks out we update the shift with timeOut value and updates user isClockedin status. 

```
shifts: {
  0: {
    id: int
    userId: int
    timeIn: date
    timeOut: date
   }
}
```
``` Javascript
Users: {
   0: {
     id: int
     password: string
     name: string
     isAdmin: boolean
     isClockedIn: boolean
    }
}
```