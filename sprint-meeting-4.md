# User story 8
## Database
### Model
### 1. Khái niệm
Model là một class, kiểu của một đối tượng. Đối tượng được miêu tả thông qua các biến và các phương thước
### 2. Code: Create model_Hoctap
Class Cauhoi{
$fillable=['cauhoi','dapan'];
}
class Thuvien extends Model
{
    public $fillable =['cau hoi'];
}
### 3.Demo
User story 9
Migration
1. Khái niệm
2. Code: Thuc hien bang code
3.Demo
# User story 10
## Eloquent ORM
### 1. Khái niệm
2. Code
Migrate
@ngthanhs1 ➜ /workspaces/WebHocTap/Hoctap (main) $ php artisan migrate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Running migrations.  

  2025_09_17_142425_create_questions_table ............................................................................................ 10.22ms DONE
  2025_09_17_142425_create_topics_table ................................................................................................ 3.53ms DONE
  2025_09_17_142426_create_choices_table ............................................................................................... 4.18ms DONE
  2025_09_17_142554_create_thongke__table .............................................................................................. 4.01ms DONE
Db:seed

### 3.Demo