Draft: JSON Settings API:
========================

:bangbang::bangbang: This is a draft! The api may be subject to change!! :bangbang::bangbang:

There are three different config values that can be set:
- [first day of week](#get-first-day-of-week)
- [time-format](#get-time-format)
- [most recently used view](#get-current-view)

**Get first day of week**
----
  Returns the first day of week that was set by user.

* **URL**

  /getFirstDay

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ firstday : "mo" }`

  * **Possible values:**

    * **Saturday:** `{ firstday : "sa" }`
    * **Sunday:** `{ firstday : "su" }`
    * **Monday:** `{ firstday : "mo" }`
  
  * **Default value:**

    * `{ firstday : "mo" }`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message: "Current user is not logged in" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/getFirstDay",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Set first day of week**
----
  Sets first day of week for logged in user

* **URL**

  /setFirstDay/{newFirstDay}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `newFirstDay=[string]`

  * **Possible values:**

    * `sa`
    * `su`
    * `mo`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ firstday : "mo" }`

  * **Possible values:**

    * **Saturday:** `{ firstday : "sa" }`
    * **Sunday:** `{ firstday : "su" }`
    * **Monday:** `{ firstday : "mo" }`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message: "Current user is not logged in" }`

  * **Code:** 422 UNPROCESSABLE ENTITY <br />
    **Content:** `{ message: "firstday not supported" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/setFirstDay/su",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Get time-format**
----
  Returns the time-format that was set by user.

* **URL**

  /getTimeFormat

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ timeformat : "24" }`

  * **Possible values:**

    * **12-hour:** `{ timeformat : "ampm" }`
    * **24-hour:** `{ timeformat : "24" }`

  * **Default value:**

    * `{ timeformat : "24" }`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message: "Current user is not logged in" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/getTimeFormat",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Set time-format**
----
  Sets time-format for logged in user

* **URL**

  /setTimeFormat/{newTimeFormat}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `newTimeFormat=[string]`

  * **Possible values:**

    * `24`
    * `ampm`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ timeformat : "24" }`

  * **Possible values:**

    * **12-hour:** `{ timeformat : "ampm" }`
    * **24-hour:** `{ timeformat : "24" }`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message: "Current user is not logged in" }`

  * **Code:** 422 UNPROCESSABLE ENTITY <br />
    **Content:** `{ message: "time-format not supported" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/setTimeFormat/ampm",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Get current view**
----
  Returns json data about a the view that was used most recently by current user.

* **URL**

  /getView

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ view : "month" }`

  * **Possible values:**

    * **Day-view:** `{ view : "agendaDay" }`
    * **Week-view:** `{ view : "agendaWeek" }`
    * **Month-view:** `{ view : "month" }`

  * **Default value:**

    * `{ view : "month" }`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message: "Current user is not logged in" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/getView",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Set current view**
----
  Sets the that was used most recently by the user

* **URL**

  /setView/{newView}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `newView=[string]`

  * **Possible values:**

    * `agendaDay`
    * `agendaWeek`
    * `month`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ view : "month" }`

  * **Possible values:**

    * **Day-view:** `{ view : "agendaDay" }`
    * **Week-view:** `{ view : "agendaWeek" }`
    * **Month-view:** `{ view : "month" }`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message: "Current user is not logged in" }`

  * **Code:** 422 UNPROCESSABLE ENTITY <br />
    **Content:** `{ message: "view not supported" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/setView/month",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```