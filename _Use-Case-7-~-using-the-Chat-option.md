.**Functional requirements covered:**

   - 7.  The user is able to use the Chat option

**Primary actor:** application's user (Admin, Kitchen worker, Hospital section worker)

**Preconditions:** The user is logged in.

**Success scenario:**

1. User clicks on chat button.
2. Small popup window appears right-botton on the screen.
3. User selects another user who will receive the message from contacts table on the left.
4. User inserts message to the message field.
5. User presses ENTER button to send the message.

**Alternative scenario(s):**

***a) Internet connection lost***

1. User sends a message, but the potential receiver doesn't receive it

**Postconditions:**

1. Message is sent to the selected user.
2. The selected user receives the message.
3. Chat messages is shown in the message window.
4. Messages are saved.

**Related issue:** [Implement the chat] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/16)