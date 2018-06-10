
## **API**

###  **Users**:
|      Field     | Type    |                                 Description                                |
|:--------------:|---------|:--------------------------------------------------------------------------:|
|    user_name   |  String |                                 user's name                                |
|   user_score   | Integer |                            current user's score                            |
| user_max_scroe | Integer |                              user's goal score                             |
|   start_time   |   long  |                       The first start time of playing                      |
|    stop_time   |   long  |                          The last time of playing                          |
|   base_value   |   long  | To adjust start point on each timer (I used Chronometer class in ListView) |
|       end      | boolean |               check value whether player reach on one's goal               |
|      turn      | boolean |          check value whether player is now playing or not(waiting)         |

### **Class table on Andorid**:
|          Class         |     extend / implements    |                                                                      Description                                                                     |
|:----------------------:|:--------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------:|
|        user_info       |    implements Parcelable   |                                                    store user's information(reference users table)                                                   |
|       users_info       |    implements Parcelable   |                                                    Container class that binds all user_info class                                                    |
|  individual_scoreboard |  extends AppCompatActivity |                            Connect and Communicate with server Do on-demand streaming service Measure total game play time                           |
|   fragment_scoreboard  |       extends Fragment     | Fragment class in an individual_scoreboard class Manage score records for all player. Bind each player's score view and user_info data using adapter |
|   adpater_percentage   |     extends BaseAdapter    |         Store user's information and view list. Adjust base time of Timer class to maintain each player's play time.         |
|          Timer         |     extends Chronometer    |              Each player's personal timer The timer only works when player plays the game (each player's timer can has a different time)             |
