# User Story 11
## CRUD
Người dùng có thể tạo, xem, chỉnh sửa và xóa dữ liệu (như người dùng, chủ đề, câu hỏi, v.v.) trong hệ thống học tập.
Laravel hỗ trợ toàn bộ các thao tác này thông qua Controller, Model, và Blade Template.
### Create
* Sử dụng CSRF Token (@csrf) để phòng chống tấn công Cross-Site Request Forgery.
* Áp dụng Validation để kiểm tra dữ liệu trước khi thêm vào cơ sở dữ liệu.

**` public function create(Request $request)`**
    **`{`**
        **`// Nếu có topic_id, hiển thị form thêm câu hỏi cho chủ đề đó`**
        **`if ($request->has('topic_id')) {`**
            **`$topic = Topic::where('id', $request->topic_id)`**
                         **`->where('user_id', auth()->user()->usergmail)`**
                         **`->firstOrFail();`**
            **`return view('questions.create', compact('topic'));`**
        **`}`**
        
        **`// Nếu không có topic_id, hiển thị trang tạo câu hỏi thông thường`**
        **`return view('cauhoi');`**
    **`}`**
### Read
* Dữ liệu được lấy bằng phương thức all() hoặc paginate() của Eloquent.
* Ví dụ: xem danh sách người dùng, chủ đề, câu hỏi, v.v.
public function index()
    {
        $topics = Topic::where('user_id', auth()->id())
            ->latest()->get();

        return view('topics.index', compact('topics'));
    }
### Edit-> @CSRF,userValidate
public function edit(Question $question)
    {
        abort_unless($question->topic->user_id === auth()->id(), 403);
        
        $question->load('choices');
        return view('questions.edit', compact('question'));
    }

    // Cập nhật câu hỏi
    public function update(Request $request, Question $question)
    