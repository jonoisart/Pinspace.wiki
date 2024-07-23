## User Story: PinSpace

### Overview

PinSpace is a social media platform where users can discover, save, and share visual content through "pins" on virtual boards. Users can create, edit, and delete pins and boards, comment on pins, and view pins from other users. 

### User Story

#### Registration and Login

**As a new user:**
1. **Visit the Landing Page:** I see a welcoming interface with options to log in or sign up.
2. **Sign Up:** 
    - I click on the "Sign Up" button.
    - I fill out the registration form with my first name, last name, username, email, and password.
    - I submit the form and receive a confirmation message.
3. **Log In:** 
    - I click on the "Log In" button.
    - I enter my email and password.
    - I submit the form and am redirected to my homepage.

#### Homepage

**As a logged-in user:**
1. **View Pins:**
    - I see a feed of pins from various users displayed on my homepage.
    - Each pin displays an image, title, and description.
2. **Navigation:**
    - I can navigate using the top menu to access "Home," "My Boards," "Pins," "Create Pin," and my profile options.

#### Creating a Board

**As a user wanting to organize my pins:**
1. **Create a Board:**
    - I navigate to the "My Boards" page.
    - I click the "Create Board" button.
    - A form appears, asking for a board description.
    - I fill out the description and submit the form.
    - The new board appears on my "My Boards" page.

#### Creating a Pin

**As a user wanting to share content:**
1. **Create a Pin:**
    - I navigate to the "Create Pin" page.
    - I fill out the form with the pin's image URL, title, and description.
    - I select a board to add the pin to from a dropdown menu.
    - I submit the form and see the new pin added to my selected board and my homepage feed.

#### Viewing and Interacting with Pins

**As a user browsing pins:**
1. **View Pin Details:**
    - I click on a pin from the homepage feed or a board.
    - I am redirected to a detailed view of the pin, displaying the image, title, description, and comments.
2. **Commenting on a Pin:**
    - Below the pin details, I see a comments section.
    - I can add a new comment by typing into a textarea and clicking "Post Comment."
    - My comment appears below the pin.
3. **Deleting a Comment:**
    - I see a "Delete" button next to my comments.
    - I click the "Delete" button, and my comment is removed.

#### Editing and Deleting Pins

**As a user managing my content:**
1. **Edit a Pin:**
    - On the pin detail page, I click the "Update Pin" button.
    - I am redirected to an edit form pre-filled with the pin's current details.
    - I update the fields as needed and submit the form.
    - The changes are reflected on the pin's detail page.
2. **Delete a Pin:**
    - On the pin detail page, I click the "Delete Pin" button.
    - A confirmation dialog appears, and I confirm the deletion.
    - The pin is removed from my boards and homepage feed.

#### Managing Boards

**As a user organizing my content:**
1. **View Boards:**
    - I navigate to the "My Boards" page to see all my created boards.
2. **Edit a Board:**
    - Next to each board, I see an "Edit" button.
    - I click the "Edit" button and update the board description in the form that appears.
    - The changes are saved and displayed on the "My Boards" page.
3. **Delete a Board:**
    - Next to each board, I see a "Delete" button.
    - I click the "Delete" button, and a confirmation dialog appears.
    - I confirm the deletion, and the board is removed from my list.

#### Logging Out

**As a user finishing my session:**
1. **Log Out:**
    - I click on my profile button in the top navigation menu.
    - I select "Log Out" from the dropdown menu.
    - I am redirected to the landing page, and my session is ended.

### Additional Features

**As a user interacting with social features:**
1. **Viewing Other Users' Pins:**
    - I can click on other users' profiles to see their boards and pins.
2. **Liking and Sharing Pins:**
    - I see options to like or share pins on social media platforms.
3. **Notification System:**
    - I receive notifications for new comments on my pins, likes, and follows.

### Challenges and Solutions

**Challenge: Ensuring Data Integrity and Security**
- **Solution:** Implement CSRF protection and thorough validation checks on all forms and API endpoints.

**Challenge: Seamless User Experience Across Devices**
- **Solution:** Design a responsive UI that adapts to different screen sizes and devices, ensuring accessibility and ease of use.

### Code Snippets

**Example: Pin Detail View**

```javascript
// PinDetail.jsx
import { useEffect } from "react";
import { useDispatch, useSelector } from "react-redux";
import { useParams, useNavigate } from "react-router-dom";
import * as pinActions from "../../store/pins";
import PinComments from "../PinComments";
import styles from "./PinDetail.module.css";

export default function PinDetail() {
    const { pinId: pinIdStr } = useParams();
    const pinId = parseInt(pinIdStr, 10);
    const dispatch = useDispatch();
    const navigate = useNavigate();
    const pin = useSelector((state) => state.pins[pinId]);

    useEffect(() => {
        dispatch(pinActions.getPinDetailsThunk(pinId));
    }, [dispatch, pinId]);

    const deletePin = () => {
        dispatch(pinActions.deletePinThunk(pin.id));
        navigate(`/pins`);
    };

    const updatePin = () => {
        navigate(`/pins/edit/${pinId}`);
    }

    if (!pin) {
        return <div>Pin (Details) Not Found!</div>;
    }

    return (
        <div className={styles.main}>
            <h1>{pin.title}</h1>
            <img src={pin.image}/>
            <div className={styles.comments}>
                <PinComments key={pinId} pinId={pinId} /> 
            </div>
            <button onClick={deletePin}>Delete Pin</button>
            <button onClick={updatePin}>Update Pin</button>
        </div>
    )
}
```

**Example: Creating a Board**

```javascript
// Boards.jsx
import { useEffect, useState } from "react";
import { useDispatch, useSelector } from "react-redux";
import { getBoardsThunk, addBoardThunk } from "../../store/boards";
import styles from "./Boards.module.css"
import BoardCard from "../BoardCard";

export default function Boards() {
  const dispatch = useDispatch();
  const boards = useSelector((state) => Object.values(state.boards));
  const user = useSelector((state) => state.session.user); 

  const [showCreate, setshowCreate] = useState(false);
  const [description, setdescription] = useState("");
  const [errors, setErrors] = useState({});

  useEffect(() => {
      dispatch(getBoardsThunk());
  }, [dispatch, user]);

  if (!boards) {
      return <div>Boards Not Found!</div>;
  }

  function reserveClick(e){
    setshowCreate(true);
  }

  const handleCreateSubmit = async (e) => {
    e.preventDefault();
    setdescription('');
    const serverResponse = await dispatch(
      addBoardThunk({ description })
    );

    if (serverResponse) {
        setErrors(serverResponse);
    } else {
      cancelCreate()
    }
  };

  function cancelCreate(){
    setdescription('');
    setshowCreate(false)
  }

  function getCreateForm(){
      return (
        <>
            <h1>Creating </h1>
            <form onSubmit={handleCreateSubmit}>
                <label>
                    Description
                    <input
                        type="text"
                        value={description}
                        onChange={(e) => setdescription(e.target.value)}
                        required
                    />
                </label>
                {errors.description && <p>{errors.description}</p>}
                <button type="submit">Create Board</button>
                <button onClick={cancelCreate}>Cancel</button>
            </form>
        </>
    );
  }

  return (
      <div className={styles.pins}>
          <button onClick={reserveClick} className='midBtn'>Create Board</button>
          {showCreate && getCreateForm()}
          {boards.map((board) => (
              <BoardCard key={board.id} board={board} />
          ))}
      </div>
  );
}
```

**Example: Adding a Comment**

```javascript
// PinComments.jsx
import { useDispatch, useSelector } from 'react-redux';
import { useEffect, useState } from 'react';
import * as commentActions from '../../store/comments';
import styles from './PinComments.module.css';

export default function PinComments({ pinId }) {
    const dispatch = useDispatch();
    const comments = useSelector((state) => Object.values(state.comments));
    const [comment, set

Comment] = useState("");

    useEffect(() => {
        dispatch(commentActions.getCommentsThunk(pinId));
    }, [dispatch, pinId]);

    const handleChange =(e) => {
        setComment(e.target.value);
    }

    const handleSubmit = () => {
        dispatch(commentActions.addCommentThunk({ comment }, pinId));
        setComment("");
    }

    const deleteComment = (commentId) => { 
        dispatch(commentActions.deleteCommentThunk(commentId));
    }

    if (!comments || comments.length === 0) {
        return <div>Be the first to comment!</div>;
    }

    const pinCommentsArr = comments.filter((comment) => comment.pinId === pinId);

    return (
        <div className={styles.container}>
            <div className={styles.header}>
                <h2>Comments</h2>
            </div>
            <div className={styles.comments}>
                {pinCommentsArr.map((comment) => (
                    <div key={comment.id} className={styles.comment}>
                        <p>{comment.comment}</p>
                        <button onClick={() => deleteComment(comment.id)}>Delete Comment</button>
                    </div>
                ))}
            </div>
            <div className={styles.newComment}>
                <textarea 
                    value={comment}
                    onChange={handleChange}
                    placeholder="Share your thoughts!"
                />
                <button onClick={handleSubmit}>Post Comment</button>
            </div>
        </div>
    )
}
```