:bangbang::bangbang: This is a draft! The api may be subject to change!! :bangbang::bangbang:

There are three different config values that can be set:
- [first day of week](#get-first-day-of-week)
- [time-format](#get-time-format)
- [most recently used view](#get-current-view)

**Get first day of week**
----
  Returns the first day of week that was set by user.

* **URL**

  /v1/firstDay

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
      url: "/v1/firstDay",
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

  /v1/firstDay/{newFirstDay}

* **Method:**

  `POST`
  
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
      url: "/v1/firstDay/su",
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Get time-format**
----
  Returns the time-format that was set by user.

* **URL**

  /v1/timeFormat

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
      url: "/v1/timeFormat",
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

  /v1/timeFormat/{newTimeFormat}

* **Method:**

  `POST`
  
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
      url: "/v1/timeFormat/ampm",
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Get current view**
----
  Returns json data about the view that was used most recently by current user.

* **URL**

  /v1/view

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
      url: "/v1/view",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Set current view**
----
  Sets the view that was used most recently by the user

* **URL**

  /v1/view/{newView}

* **Method:**

  `POST`
  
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
      url: "/v1/view/month",
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```