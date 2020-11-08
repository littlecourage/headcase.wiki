# Postgres Database Schema

## ```users```
| column name  | data type  | details  |
|:--|:--|:--|
| ```id```  | integer  | not null, primary key  |
| ```email```  | string  | not null, indexed, unique  |
| ```first_name```  | string  | not null |
| ```last_name```  | string  | not null  |
| ```password_digest```  | string  | not null  |
| ```session_token```  | string  | not null, indexed, unique  |
| ```created_at```  | datetime  | not null  |
| ```updated_at```  | datetime  | not null  |

* index on ```email, unique: true```
* index on ```session_token, unique: true```

## ```packs```
| column name  | data type  | details  |
|:--|:--|:--|
| ```id```  | integer  | not null, primary key  |
| ```created_at```  | datetime  | not null  |
| ```updated_at```  | datetime  | not null  |

## ```meditations```
| column name  | data type  | details  |
|:--|:--|:--|
| ```id```  | integer  | not null, primary key  |
| ```pack_id```  | integer  | not null, indexed, foreign key  |
| ```created_at```  | datetime  | not null  |
| ```updated_at```  | datetime  | not null  |

* ```pack_id``` references ```packs```
* index on ```pack_id```

## ```user's packs```
| column name  | data type  | details  |
|:--|:--|:--|
| ```id```  | integer  | not null, primary key  |
| ```user_id```  | integer  | not null, indexed, foreign key  |
| ```pack_id```  | integer  | not null, indexed, foreign key  |
| ```completed```  | boolean  | not null, default: false  |
| ```created_at```  | datetime  | not null  |
| ```updated_at```  | datetime  | not null  |

* ```user_id``` references ```users```
* ```pack_id``` references ```packs```
* index on ```[:pack_id, :user_id], unique: true``` 
