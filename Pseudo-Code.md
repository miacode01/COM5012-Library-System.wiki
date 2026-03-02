START

CREATE bookmenu
CREATE borrowedbooks
CREATE usermenu (username, password)

SET loggedin = FALSE

WHILE loggedin = FALSE
      DISPLAY "Enter username:"
      INPUT username

      DISPLAY "Enter password:"
      INPUT password

      IF username and password match a user in usermenu THEN
      SET loggedin = TRUE
      DISPLAY "Book Inventory"
   ELSE
      DISPLAY "Try again"
      ENDIF
ENDWHILE

REPEAT
      DISPLAY "1.View Books"
      DISPLAY "2.Return Books"
      DISPLAY "3 Logout. "
      INPUT choice

      IF choice = 1 THEN
      INPUT booktitle
      IF booktitle is in bookmenu THEN
         REMOVE booktitle from bookmenu
      ADD booktitle to borrowedbooks
      DISPLAY "Book borrowed"
   ELSE
      DISPLAY "No borrowed books"
   ENDIF
ENDIF

IF choice = 2 THEN
          INPUT booktitle
       IF booktitle is in borrowedbooks THEN
       REMOVE booktitle from borrowedbooks
       ADD booktitle to bookmenu
       DISPLAY "Book returned!"
    ELSE
       DISPLAY "No borrowed books"
   ENDIF
ENDIF

UNTIL choice = 3

DISPLAY "Log out"
END