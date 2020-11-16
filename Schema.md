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
| ```title```  | string  | not null  |
| ```category```  | string  | not null  |
| ```created_at```  | datetime  | not null  |
| ```updated_at```  | datetime  | not null  |

* index on ```title, unique: true```

## ```meditations```
| column name  | data type  | details  |
|:--|:--|:--|
| ```id```  | integer  | not null, primary key  |
| ```pack_id```  | integer  | not null, indexed, foreign key  |
| ```order```  | integer  | not null |
| ```audio_id```  | integer  | not null, indexed, foreign key  |
| ```created_at```  | datetime  | not null  |
| ```updated_at```  | datetime  | not null  |

* ```pack_id``` references ```packs```
* ```audio_id``` references ```audio_tracks```
* index on ```pack_id```
* index on ```audio_id```

## ```user_packs```
| column name  | data type  | details  |
|:--|:--|:--|
| ```id```  | integer  | not null, primary key  |
| ```user_id```  | integer  | not null, indexed, foreign key  |
| ```pack_id```  | integer  | not null, indexed, foreign key  |
| ```created_at```  | datetime  | not null  |
| ```updated_at```  | datetime  | not null  |

* ```user_id``` references ```users```
* ```pack_id``` references ```packs```
* index on ```[:pack_id, :user_id], unique: true```

## ```meditation_completions```
| column name  | data type  | details  |
|:--|:--|:--|
| ```id```  | integer  | not null, primary key  |
| ```meditation_id```  | integer  | not null, indexed, foreign key  |
| ```user_pack_id```  | integer  | not null, indexed, foreign key  |
| ```created_at```  | datetime  | not null  |
| ```updated_at```  | datetime  | not null  |

* ```user_pack_id``` references ```user_packs```
* ```meditation_id``` references ```meditations```

## ```audio_tracks```
| column name  | data type  | details  |
|:--|:--|:--|
| ```id```  | integer  | not null, primary key  |
| ```created_at```  | datetime  | not null  |
| ```updated_at```  | datetime  | not null  |