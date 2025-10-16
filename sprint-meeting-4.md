# User story 8
## Database
## Model
### 1. Khái niệm
Model là một class, kiểu của một đối tượng. Đối tượng được miêu tả thông qua các biến và các phương thước
### 2. Code: Create model_Hoctap
class Question extends Model
{
    use HasFactory;

    protected $fillable = ['topic_id', 'content'];

    // Quan hệ
    public function topic()   { return $this->belongsTo(Topic::class); }
    public function choices() { return $this->hasMany(Choice::class); }

    // Helper: ID đáp án đúng (nếu bạn thiết kế 1 đáp án đúng)
    public function correctChoiceId(): ?int
    {
        $choice = $this->choices()->where('is_correct', true)->first();
        return $choice?->id;
    }
}
}
class Question extends Model
{
    use HasFactory;

    protected $fillable = ['topic_id', 'content'];

    // Quan hệ
    public function topic()   { return $this->belongsTo(Topic::class); }
    public function choices() { return $this->hasMany(Choice::class); }

    // Helper: ID đáp án đúng (nếu bạn thiết kế 1 đáp án đúng)
    public function correctChoiceId(): ?int
    {
        $choice = $this->choices()->where('is_correct', true)->first();
        return $choice?->id;
    }
}
class Choice extends Model
{
    use HasFactory;

    protected $fillable = ['question_id', 'content', 'is_correct'];

    protected $casts = [
        'is_correct' => 'boolean',
    ];

    // Quan hệ
    public function question() { return $this->belongsTo(Question::class); }
}
class ThongKe extends Model
{
    use HasFactory;

    protected $table = 'thongke';

    protected $fillable = [
        'user_id','topic_id','score','total_questions',
        'started_at','finished_at'
    ];

    protected $casts = [
        'started_at'  => 'datetime',
        'finished_at' => 'datetime',
    ];

    public function user(){ return $this->belongsTo(User::class); }
    public function topic(){ return $this->belongsTo(Topic::class); }

    // % đúng = score / total_questions * 100
    public function getAccuracyAttribute(): float
    {
        return $this->total_questions > 0
            ? round($this->score * 100 / $this->total_questions, 2)
            : 0.0;
    }
}
### 3.Demo