<tr><th><h2>Users</h2></th></tr>
<table>
  <tr>
    <th>Column name</th>
    <th>Data type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>username</td>
    <td>string</td>
    <td>not null, unique, index</td>
  </tr>
  <tr>
    <td>email</td>
    <td>string</td>
    <td>not null, unique, index</td>
  </tr>
  <tr>
    <td>password_digest</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>session_token</td>
    <td>string</td>
    <td>not null, unique, index</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>not null </td>
  </tr>
</table>

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


***

<tr><th><h2>Collections</h2></th></tr>

<table>
  <tr>
    <th>Column name</th>
    <th>Data type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>author_id</td>
    <td>integer</td>
    <td>not null, foreign key, index</td>
  </tr>
  <tr>
    <td>title</td>
    <td>string</td>
    <td>not null</td>
  </tr>
</table>

* `author_id` references `users`
* index on `author_id`


***

<tr><th><h2>Boards</h2></th></tr>

<table>
  <tr>
    <th>Column name</th>
    <th>Data type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>author_id</td>
    <td>integer</td>
    <td>not null, foreign key, index</td>
  </tr>
  <tr>
    <td>title</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>collection_id</td>
    <td>integer</td>
    <td>not null, foreign key, index</td>
  </tr>
  <tr>
    <td>order</td>
    <td>integer</td>
    <td>not null</td>
  </tr>
</table>

* `author_id` references `users`
* `collection_id` references `collections`
* index on `author_id`
* index on `collection_id`

***

<tr><th><h2>Board Columns</h2></th></tr>

<table>
  <tr>
    <th>Column name</th>
    <th>Data type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>board_id</td>
    <td>integer</td>
    <td>not null, foreign key, index</td>
  </tr>
  <tr>
    <td>title</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>order</td>
    <td>integer</td>
    <td>not null</td>
  </tr>
</table>

* `board_id` references `boards`
* index on `board_id`

***

<tr><th><h2>Cards</h2></th></tr>

<table>
  <tr>
    <th>Column name</th>
    <th>Data type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>author_id</td>
    <td>integer</td>
    <td>not null, foreign key, index</td>
  </tr>
  <tr>
    <td>archived</td>
    <td>boolean</td>
    <td>not null, default: false</td>
  </tr>
  <tr>
    <td>title</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>color</td>
    <td>integer</td>
    <td>optional</td>
  </tr>
  <tr>
    <td>due_date</td>
    <td>date</td>
    <td>optional</td>
  </tr>
  <tr>
    <td>description</td>
    <td>text</td>
    <td>optional</td>
  </tr>
  <tr>
    <td>board_column_id</td>
    <td>integer</td>
    <td>not null, foreign key, index</td>
  </tr>
  <tr>
    <td>order</td>
    <td>integer</td>
    <td>not null</td>
  </tr>
</table>

* `author_id` references `users`
* `board_column_id` references `board_columns`
* index on `author_id`
* index on `board_column_id`

***

<tr><th><h2>Tags</h2></th></tr>

<table>
  <tr>
    <th>Column name</th>
    <th>Data type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>card_id</td>
    <td>integer</td>
    <td>not null, foreign key, index</td>
  </tr>
  <tr>
    <td>color</td>
    <td>string</td>
    <td>optional</td>
  </tr>
</table>

* `card_id` references `cards`
* index on `card_id`

***

<tr><th><h2>Comments</h2></th></tr>

<table>
  <tr>
    <th>Column name</th>
    <th>Data type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>author_id</td>
    <td>integer</td>
    <td>not null, foreign key, index</td>
  </tr>
  <tr>
    <td>body</td>
    <td>text</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>card_id</td>
    <td>integer</td>
    <td>not null, foreign key, index</td>
  </tr>
</table>

* `author_id` references `users`
* `card_id` references `cards`
* index on `author_id`
* index on `card_id`

***

<tr><th><h2>Members</h2></th></tr>

<table>
  <tr>
    <th>Column name</th>
    <th>Data type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>member_id</td>
    <td>integer</td>
    <td>not null, foreign key, index</td>
  </tr>
  <tr>
    <td>association_type</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>association_id</td>
    <td>integer</td>
    <td>not null, foreign key, index</td>
  </tr>
</table>

* `member_id` references `users`
* `association_id` is a polymorphic reference to `collections`, `boards`, `board_columns`, `cards`
* index on `[:member_id, :association_id, :association_type], unique: true`