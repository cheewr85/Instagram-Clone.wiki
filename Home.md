# 핵심 기능 구현 코드 및 방법
- [로그인 가입하기 기능](https://github.com/cheewr85/Instagram-Clone/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B0%80%EC%9E%85%ED%95%98%EA%B8%B0-%EA%B8%B0%EB%8A%A5)
- [POST List 기능](https://github.com/cheewr85/Instagram-Clone/wiki/POST-List-%EA%B8%B0%EB%8A%A5)
- [글과 사진 업로그 기능](https://github.com/cheewr85/Instagram-Clone/wiki/%EA%B8%80%EA%B3%BC-%EC%82%AC%EC%A7%84-%EC%97%85%EB%A1%9C%EB%93%9C-%EA%B8%B0%EB%8A%A5)
- [로그아웃 기능](https://github.com/cheewr85/Instagram-Clone/wiki/%EB%A1%9C%EA%B7%B8%EC%95%84%EC%9B%83-%EA%B8%B0%EB%8A%A5)
- [내 POST 확인 기능](https://github.com/cheewr85/Instagram-Clone/wiki/%EB%82%B4-POST-%ED%99%95%EC%9D%B8-%EA%B8%B0%EB%8A%A5)

## 최종 화면 및 코드

### MasterApplication.kt
```kotlin
package techtown.org.outstagram

import android.app.Application
import android.content.Context
import com.facebook.stetho.Stetho
import com.facebook.stetho.okhttp3.StethoInterceptor
import okhttp3.Interceptor
import okhttp3.OkHttpClient
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory

class MasterApplication: Application() {

    // Retrofit Interface 사용
    lateinit var service : RetrofitService

    override fun onCreate() {
        super.onCreate()
        Stetho.initializeWithDefaults(this) // Stetho를 Init을 함
        createRetrofit() // 앱 시작하자마자 돌림
    }

    // Retrofit을 만드는 함수
    fun createRetrofit() {
        // Interceptor로 통신 가로챔
        val header = Interceptor {
            val original = it.request() // it 키워드 활용해서 Interceptor를 씀

            // 로그인 유무 확인
            if(checkIsLogin()){
                // token이 있다면 let 블럭을 함, let을 할 경우 받은 token을 저장함(블럭의 결과값을 리턴함)
                getUserToken()?.let{token ->
                    val request = original.newBuilder()
                            .header("Authorization", "token " + token)
                            .build()
                    it.proceed(request)
                }


            }else{ // 로그인이 안되어 있다면 original을 그냥 내보냄
                it.proceed(original)
            }


        }

        val client = OkHttpClient.Builder()
                .addInterceptor(header)
                .addNetworkInterceptor(StethoInterceptor())
                .build()

        val retrofit = Retrofit.Builder()
                .baseUrl("http://mellowcode.org/")
                .addConverterFactory(GsonConverterFactory.create()) // JSON형태로 받아서 넘겼기 때문에 이를 GSON으로 변환해야 하지만 이를 Retrofit2를 활용하여서 처리를 함
                .client(client)
                .build()
        service = retrofit.create(RetrofitService::class.java) // 인스턴스로 서비스 구현함
    }

    // sharepreference로 통신을 했을 때 call로 구현을 했기 때문에 emailsignup activity에서 sharepreference로 저장을 하고 이 값을 받아서 확인할 수 있음, 아래의 함수를 통해서
    // 이 token을 활용해서 로그인 유무와 토큰 유무를 확인하는 메인 통신을 만든 것임, sharedpreference에서 키 값을 login_sp로 뒀기 때문에 어디서든 활용 가능한 것임
    // token 유무
    fun checkIsLogin(): Boolean {
        val sp = getSharedPreferences("login_sp", Context.MODE_PRIVATE)
        val token = sp.getString("login_sp","null")
        if (token != "null") return true
        else return false
    }

    // token 값을 받음
    fun getUserToken(): String? {
        val sp = getSharedPreferences("login_sp", Context.MODE_PRIVATE)
        val token = sp.getString("login_sp","null")
        if(token == "null") return null // null이면 null을 내보내고
        else return token // 아니면 token을 내보냄
    }


}
```

### RetrofitService.kt
```kotlin
package techtown.org.outstagram

import okhttp3.MultipartBody
import okhttp3.RequestBody
import retrofit2.Call
import retrofit2.http.*

interface RetrofitService {
    // 인터페이스는 사용할 HTTP CRUD 동작을 정의해 놓는 것임
    // 즉 서버에서 HTTP Method 방식으로 어떻게 처리할 것인지 이 인터페이스에 정의를 함
    // POST -> CRUD의 Create(생성) 방식, BODY에 전송할 데이터를 담아서 서버에 생성함
//    @POST("user/signup/") // baseUrl 기준으로 요청할 URL 주소
//    fun register(
//            // Body에 전송할 DTO 객체로 Register를 만듬, 해당 객체는 Serializable을 통해서 보낼 준비와 JSON 형태로 받을 준비 완료됨
//            // Body 어노테이션을 통해서 해당 메소드를 사용해서 보냄
//            @Body register : Register
//    ): Call<User> // 여기서 우리가 짠 서버 API에서는 Register인 username과 password1, password2를 보내면 username과 token을 응답해주는데 이 부분 역시 User라는 DTO를 만들어서 객체로 Call을 받음
//    // 그리고 그대로 이 객체가 CallBack으로 받음

    @POST("user/signup/")
    @FormUrlEncoded // form-urlencoded : 키-값 방식, &(구분자) 사용, Key-Value & Key-Value
    fun register(
        @Field("username")username : String,
        @Field("password1")password1 : String,
        @Field("password2")password2 : String
    ): Call<User>

    // POST 방식으로 key-value로 동일하게 넘김, signup과 유사한 방식임
    // 응답 받을 때 token을 받지만 User 타입을 그대로 받음, 선택적으로 받을 수 있음, User 타입이 다른게 있어도 token만 받을 것임
    @POST("user/login/")
    @FormUrlEncoded
    fun login(
        @Field("username")username : String,
        @Field("password")password : String
    ):Call<User>


    // GET 방식으로 해당 JSON 데이터를 다 받아옴
    // JSON으로 받을 데이터를 Post 객체로 넘겨서 받음
    // 해당 객체를 ArrayList에 담아서 Post 리스트로 쭉 받아서 나오게 함, 그러기 위한 함수
    @GET("instagram/post/list/all/")
    fun getAllPosts():Call<ArrayList<Post>>

    // 사진을 업로드하기 위한 API
    @Multipart // 파트가 여러개임을 나타냄
    @POST("instagram/post/")
    fun uploadPost(
        // 이미지와 글을 올릴 것이므로 아래와 같이 설정해서 함
        @Part image : MultipartBody.Part,
        @Part ("content")requestBody : RequestBody
    ):Call<Post> // Post에서 Content와 Image를 다루기 때문에 결과값으로 해당 객체를 받음

    @GET("post/list/")
    fun getUserPostList():Call<ArrayList<Post>>
}
```

### User.kt
```kotlin
package techtown.org.outstagram

import java.io.Serializable

class User(
        var username : String? = null,
        var token : String? = null
): Serializable
```

### Post.kt
```kotlin
package techtown.org.outstagram

import java.io.Serializable

class Post(
        // Post 리스트에 필요한 owner, content, image Url을 받아서 옴
        // 거기서 받아오는 데이터에 대해서 String으로 받음 User 데이터 객체를 받는것과 동일함
        // Serializable, 액티비티, 즉 PostList에 보낼 준비가 됨
        // 해당 클래스를 매개로 Post에 데이터를 보이게 함
    val owner : String? = null,
    val content : String? = null,
    val image : String? = null
): Serializable
```

### EmailSignUp화면
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".EmailSignupActivity">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="150dp"
        android:layout_marginBottom="60dp"
        android:gravity="center"
        android:text="OutStagram"
        android:textColor="#564B4B"
        android:textSize="60dp"/>

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:padding="56dp"
            android:orientation="vertical">


            <EditText
                android:id="@+id/username_inputbox"
                android:layout_width="match_parent"
                android:layout_height="40dp"
                android:layout_gravity="center"
                android:layout_marginBottom="32dp"
                android:gravity="center"
                android:background="#ffffff"
                android:textColorHint="#383A3C"
                android:hint="아이디를 입력해주세요"/>

            <EditText
                android:id="@+id/password1_inputbox"
                android:layout_width="match_parent"
                android:layout_height="40dp"
                android:layout_gravity="center"
                android:layout_marginBottom="6dp"
                android:gravity="center"
                android:inputType="textPassword"
                android:background="#ffffff"
                android:textColorHint="#383A3C"
                android:hint="비밀번호를 입력해주세요"/>

            <EditText
                android:id="@+id/password2_inputbox"
                android:layout_width="match_parent"
                android:layout_height="40dp"
                android:layout_gravity="center"
                android:layout_marginBottom="6dp"
                android:gravity="center"
                android:inputType="textPassword"
                android:background="#ffffff"
                android:textColorHint="#383A3C"
                android:hint="비밀번호를 다시 입력해주세요"/>


        </LinearLayout>

    <TextView
        android:id="@+id/register"
        android:layout_width="200dp"
        android:layout_height="wrap_content"
        android:layout_marginBottom="16dp"
        android:gravity="center"
        android:paddingRight="32dp"
        android:paddingLeft="32dp"
        android:paddingTop="16dp"
        android:layout_gravity="center"
        android:background="#948F8F"
        android:textStyle="bold"
        android:textSize="18dp"
        android:text="가입하기"/>

    <TextView
        android:id="@+id/login"
        android:layout_width="200dp"
        android:layout_height="wrap_content"
        android:layout_marginBottom="32dp"
        android:gravity="center"
        android:paddingRight="32dp"
        android:paddingLeft="32dp"
        android:paddingTop="16dp"
        android:layout_gravity="center"
        android:background="#948F8F"
        android:textStyle="bold"
        android:textSize="18dp"
        android:text="로그인 하기"/>

</LinearLayout>
```

### EmailSignUpActivity.kt
```kotlin
package techtown.org.outstagram

import android.app.Activity
import android.content.Context
import android.content.Intent
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.util.Log
import android.widget.EditText
import android.widget.TextView
import android.widget.Toast
import org.w3c.dom.Text
import retrofit2.Call
import retrofit2.Callback
import retrofit2.Response

class EmailSignupActivity : AppCompatActivity() {

    // 입력 받은 아이디, 비밀번호를 받기 위해서 EditText 객체를 선언함, 즉 EditText라는 요소는 이미 만들어져 있으므로 이를 사용하기 위해서 선언한 것임
    // 그런데 여기서 내가 받을 것은 아이디 비밀번호 이므로 해당 변수명에 맞게 이름을 짓고 이에 맞는 EditText를 선언함
    // lateinit -> 코틀린 상에서는 객체를 선언할 때 속성을 초기화도 같이 해줘야 하는데 함수를 통해서 onCreate에서 View를 찾아서 연결해줄 것이기 때문에 lateinit을 통해서 초기화를 늦춤
    lateinit var usernameView: EditText
    lateinit var userPassword1View: EditText
    lateinit var userPassword2View: EditText
    lateinit var registerBtn : TextView
    lateinit var loginBtn : TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // 로그인이 되어 있으면 바로 POSTList 액티비티로 넘어가게 함, MasterApplication에 있는 함수를 통해서 로그인 확인함
        if((application as MasterApplication).checkIsLogin()){
            // POSTList로 넘어가게끔 인텐트 처리함
            finish() // 시작은 런처 액티비티로 시작하니깐 로그인이 확인됐다면 런처 액티비티는 볼 필요가 없으니 종료시키고 바로 넘어감
            startActivity(Intent(this, OutStagramPostListActivity::class.java))
        } else { // 로그인이 되어 있지 않다면 현재 액티비티를 그려주고 회원가입 혹은 로그인 하게끔 처리를 함
            setContentView(R.layout.activity_email_signup)
            initView(this@EmailSignupActivity) // 켜자마자 첫 화면으로 나오고 해당 View들과 상호작용을 해서 넘어갔을 경우 처리를 하기 위해서 onCreate에 바로 시작해서 선언
            setupListener(this)
        }
    }

    // lateinit을 통해서 초기화를 늦춤, 이를 통해 이 함수에서 초기화할 수 있음
    // xml로 그린 View는 단순히 View만의 역할을 하는데 여기서 아이디와 비밀번호를 입력한 것을 받아서 서버와 통신을 하는 이벤트를 처리해야하기 때문에 findViewById로 해당 뷰를 찾고 연결함
    // View 자체는 껍데기에 불과함, 이를 연결해서 이벤트 처리하고 상호작용하기 위해서 소스코드 파일에 연결해서 구현시켜줘야 함
    fun initView(activity : Activity){
        usernameView = activity.findViewById(R.id.username_inputbox)
        userPassword1View = activity.findViewById(R.id.password1_inputbox)
        userPassword2View = activity.findViewById(R.id.password2_inputbox)
        registerBtn = activity.findViewById(R.id.register)
        loginBtn = activity.findViewById(R.id.login)
    }

    fun setupListener(activity : Activity){
        registerBtn.setOnClickListener {
            register(this@EmailSignupActivity)
        }
        loginBtn.setOnClickListener {
            startActivity(
                Intent(this@EmailSignupActivity, LoginActivity::class.java)
            )
        }
    }

    fun register(activity: Activity) {
        val username = getUserName()
        val password1 = getUserPassword1()
        val password2 = getUserPassword2()

        // register라는 객체를 만들어서 입력받은 데이터를 보내기 위해서 위에서 해당 입력값을 받고 Register 객체를 만들어서 파라미터로 넘겨준뒤
//        val register = Register(username, password1, password2)

        // RetrofitService에서 사용하는 register함수를 이용 POST 요청을 하기 위해서 위에서 객체로 만들고 넘겨받은 인풋값을 가지고 요청을 보냄
        // 그리고 요청하고 보낸 뒤 받는 값은 User이기 때문에 이 값을 Callback으로 받음
        // application 단으로 선언했기 때문에 여기서 이 application을 MasterApplication으로 타입 캐스팅을 함
        // 그 이후 MasterApplication에 있는 Retrofit service interface를 이용해서 함수를 쓸 것이므로 선언함
        // 그리고 여기에 있는 service에서 register에서 객체 DTO로 이 함수에 있는 register를 매개변수로 받은 변수를 넘겨준다음 , enqueue 비동기로 실행을 함
        // 비동기 실행 즉 요청과 응답을 별개로 진행시킴
        // 그리고 통신을 register로 보내뒤 post 요청을 해버린 다음, 여기서 Interface에서 응답을 User로 받기로 했으므로 통신종료 후 이벤트 처리를 위해 CallBack을 등록함
        (application as MasterApplication).service.register(
                username, password1, password2
        ).enqueue(object : Callback<User>{
            // 2개를 implements 받음
            // 등록받은 CallBack User에서 onResponse는 성공 onFailure는 실패임, 이를 아래와 같이 메인스레드에서 처리함, 토스트 메시지 띄움
            override fun onFailure(call: Call<User>, t: Throwable) {
                // Callback이 실패했을 경우, Toast 메시지를 띄움
                Toast.makeText(activity, "가입에 실패 하였습니다.", Toast.LENGTH_LONG).show()

            }

            override fun onResponse(call: Call<User>, response: Response<User>) {
                if(response.isSuccessful){
                    // 정상적으로 응답을 받았을 경우
                    Toast.makeText(activity, "가입에 성공하였습니다.", Toast.LENGTH_LONG).show()
                    // 성공 결과로 token을 받음, 그전에 user를 먼저 받음
                    val user = response.body()
                    val token = user!!.token!! // 여기서 응답받은 body는 token을 다시 주기 때문에 해당 값을 token으로 가져옴(null 일 수 있음, 서버상 완벽히 구현이 안되어 있으므로)
                    saveUserToken(token, activity) // 그리고 받은 token과 현재 activity를 넘겨줌
                    // sharedPreference에 token 값이 없을 것이므로 다시 호출해서 header에 붙을 수 있게끔 설정을 별도로 함
                    (application as MasterApplication).createRetrofit()
                    activity.startActivity(
                        Intent(activity, OutStagramPostListActivity::class.java)
                    )
                }
            }

        })
    }

    fun saveUserToken(token: String, activity: Activity) {
        // onResponse에서 사용함 login_sp가 key이고 token이 value임 해당 값을 받아서 sharepreference로 저장함
        // sharedpreference와 token의 key 값 모두 login_sp로 설정했음
        // token을 받아서 sharedpreference에 저장을 함
        // application에서만 사용 가능, 즉 현재 화면에서 사용하기 위함
        // login_spㄹ라는 key값을 가지고 token을 넣어줌
        val sp = activity.getSharedPreferences("login_sp", Context.MODE_PRIVATE)
        val editor = sp.edit() // 에디터를 통해서 넣어줌
        editor.putString("login_sp", token) // 에디터를 통해서 login_sp에 token 값을 넘겨줌
        editor.commit() // 데이터를 넣음 commit
    }

    // initView 메소드를 통해서 선언한 EditText 인스턴스들을 findViewById로 연결을 한 뒤 거기서 입력한 데이터를 받기 위한 함수를 아래와 같이 만듬
    // 각각 아이디 비밀번호 등을 받아올 수 있음
    fun getUserName(): String{
        return usernameView.text.toString()
    }

    fun getUserPassword1(): String{
        return userPassword1View.text.toString()
    }

    fun getUserPassword2(): String{
        return userPassword2View.text.toString()
    }
}
```

### Login화면
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".LoginActivity">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="150dp"
        android:layout_marginBottom="60dp"
        android:gravity="center"
        android:text="OutStagram"
        android:textColor="#564B4B"
        android:textSize="60dp"/>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:padding="56dp"
        android:orientation="vertical">


        <EditText
            android:id="@+id/username_inputbox"
            android:layout_width="match_parent"
            android:layout_height="40dp"
            android:layout_gravity="center"
            android:layout_marginBottom="32dp"
            android:gravity="center"
            android:background="#ffffff"
            android:textColorHint="#383A3C"
            android:hint="아이디를 입력해주세요"/>

        <EditText
            android:id="@+id/password_inputbox"
            android:layout_width="match_parent"
            android:layout_height="40dp"
            android:layout_gravity="center"
            android:layout_marginBottom="6dp"
            android:gravity="center"
            android:inputType="textPassword"
            android:background="#ffffff"
            android:textColorHint="#383A3C"
            android:hint="비밀번호를 입력해주세요"/>



    </LinearLayout>

    <TextView
        android:id="@+id/register"
        android:layout_width="200dp"
        android:layout_height="wrap_content"
        android:layout_marginBottom="16dp"
        android:gravity="center"
        android:paddingRight="32dp"
        android:paddingLeft="32dp"
        android:paddingTop="16dp"
        android:layout_gravity="center"
        android:background="#948F8F"
        android:textStyle="bold"
        android:textSize="18dp"
        android:text="가입하기"/>

    <TextView
        android:id="@+id/login"
        android:layout_width="200dp"
        android:layout_height="wrap_content"
        android:layout_marginBottom="32dp"
        android:gravity="center"
        android:paddingRight="32dp"
        android:paddingLeft="32dp"
        android:paddingTop="16dp"
        android:layout_gravity="center"
        android:background="#948F8F"
        android:textStyle="bold"
        android:textSize="18dp"
        android:text="로그인 하기"/>

</LinearLayout>
```

### LoginActivity.kt
```kotlin
package techtown.org.outstagram

import android.app.Activity
import android.content.Context
import android.content.Intent
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.widget.Toast
import kotlinx.android.synthetic.main.activity_login.*
import retrofit2.Call
import retrofit2.Callback
import retrofit2.Response

class LoginActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_login)

        // register 즉 가입하기 버튼 누르면 가입하기 화면으로 넘어가서 처리하게끔 인텐트 처리를 함
        // 현재 Activity에서 -> EmailSignup에 이벤트 처리하게끔 넘어감
        register.setOnClickListener(){
            val intent = Intent(this, EmailSignupActivity::class.java)
            startActivity(intent)
        }

        // 로그인하기 버튼 눌렀을 때 로그인을 하게끔 처리함
        login.setOnClickListener{
            // user, password 입력 받은 것을 String으로 받음
            val username = username_inputbox.text.toString()
            val password = password_inputbox.text.toString()
            // RetrofitService 인터페이스에서 만든 login 함수를 적용시킴, String으로 받은 값을 파라미터로 넘김, 통신을 함
            (application as MasterApplication).service.login(
                    username, password
            ).enqueue(object : Callback<User>{
                override fun onFailure(call: Call<User>, t: Throwable) {

                }

                override fun onResponse(call: Call<User>, response: Response<User>) {
                    // 성공을 했을 경우 통신에
                    if(response.isSuccessful){
                        val user = response.body() // 성공적으로 처리 받았을 때 User 객체의 값을 받음
                        val token = user!!.token!! // 그 중 token을 받음
                        saveUserToken(token, this@LoginActivity) // 현재 Activity에 token 값을 저장해줌(sharedPreference로)
                        (application as MasterApplication).createRetrofit() // header에 token을 추가해줘야 하기 때문에 Retrofit 사용
                        Toast.makeText(this@LoginActivity, "로그인 하셨습니다", Toast.LENGTH_LONG).show()
                        startActivity(
                            Intent(this@LoginActivity, OutStagramPostListActivity::class.java)
                        )
                    }

                }

            })
        }

    }

    // token 값을 저장함 login_sp로 받았음
    fun saveUserToken(token : String, activity : Activity) {
        val sp = activity.getSharedPreferences("login_sp", Context.MODE_PRIVATE)
        val editor = sp.edit()
        editor.putString("login_sp", token)
        editor.commit()
    }


}
```

### POSTList 화면
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".OutStagramPostListActivity">

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/post_recyclerview"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"/>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="60dp"
        android:orientation="horizontal">

        <TextView
            android:id="@+id/all_list"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#FFEB3B"
            android:textSize="20dp"
            android:text="전체"/>

        <TextView
            android:id="@+id/my_list"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#4CAF50"
            android:textSize="20dp"
            android:text="본인"/>

        <TextView
            android:id="@+id/upload"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#8BC34A"
            android:textSize="20dp"
            android:text="업로드"/>

        <TextView
            android:id="@+id/user_info"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#CDDC39"
            android:textSize="20dp"
            android:text="정보"/>

    </LinearLayout>

</LinearLayout>
```
- ItemView 레이아웃
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="16dp"
    android:orientation="vertical">

    <ImageView
        android:id="@+id/post_img"
        android:layout_width="match_parent"
        android:layout_height="300dp"
        android:layout_marginBottom="6dp"
        android:scaleType="centerCrop"/>

    <TextView
        android:id="@+id/post_owner"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textSize="20dp"
        android:layout_marginBottom="6dp"
        android:textColor="#000000"/>

    <TextView
        android:id="@+id/post_content"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textSize="24dp"
        android:textColor="#212020"/>

</LinearLayout>
```

### OutStagramPostListActivity.kt
```kotlin
package techtown.org.outstagram

import android.content.Intent
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.ImageView
import android.widget.TextView
import androidx.recyclerview.widget.LinearLayoutManager
import androidx.recyclerview.widget.RecyclerView
import com.bumptech.glide.Glide
import com.bumptech.glide.RequestManager
import kotlinx.android.synthetic.main.activity_out_stagram_post_list.*
import retrofit2.Call
import retrofit2.Callback
import retrofit2.Response


class OutStagramPostListActivity : AppCompatActivity() {

    lateinit var glide: RequestManager

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_out_stagram_post_list)

        glide = Glide.with(this) // 현재 Activity로부터 View를 가져옴

        // Retrofit Interface에서 GET 어노테이션으로 Post의 데이터를 POST 클래스의 Callback 하게끔 설정한 함수를 실행함
        (application as MasterApplication).service.getAllPosts().enqueue(
            object : Callback<ArrayList<Post>>{ // Post 객체를 Callback 받아서 ArrayList로 받음
                override fun onFailure(call: Call<ArrayList<Post>>, t: Throwable) {
                }

                override fun onResponse(
                    call: Call<ArrayList<Post>>,
                    response: Response<ArrayList<Post>>
                ) {
                    // 성공적으로 응답을 받았다면
                    if(response.isSuccessful){
                        val postList = response.body() // 필요한 데이터를 모두 postList에 담음, owner, content, image를 POST 객체로 담았으므로 리턴받은 값으로 연결지음
                        val adapter = PostAdapter(
                            postList!!, // PostAdapter 활용, 여기서 매개변수 postList를 받으면 이 값을 ArrayList로 return을 받기 때문에 이 값이 그대로 PostAdapter ArrayList로 자연스럽게 담기면서 저장되고 넘김
                            LayoutInflater.from(this@OutStagramPostListActivity), // 현재 레이아웃에서 사용함
                            glide // 사진 처리를 위한 Glide 라이브러리 활용함, 현재 Activity에서 시작
                        )
                        post_recyclerview.adapter = adapter // 위에서만든 adapter를 적용함
                        post_recyclerview.layoutManager = LinearLayoutManager(this@OutStagramPostListActivity) // 현재 xml에서 정의한 Recyclerview에 대해서 LinearLayout을 적용시킴
                    }
                }

            }
        )
        // 본인 버튼을 누르면 MyList 액티비티로 넘어감
        my_list.setOnClickListener { startActivity(Intent(this, OutStagramUserInfo::class.java))}
        // 업로드 버튼을 누르면 upload 액티비티로 넘어감
        upload.setOnClickListener { startActivity(Intent(this, OutStagramMyPostListActivity::class.java))}
        // 정보 버튼을 누르면 user_info 액티비티로 넘어가게 함
        user_info.setOnClickListener { startActivity(Intent(this, OutStagramUploadActivity::class.java))}

    }


}

class PostAdapter(
    var postList: ArrayList<Post>, // Post 리스트로 그릴 데이터 클래스를 넘김 ArrayList에 생성함, 데이터를 받음
    val inflater: LayoutInflater, // LayoutInflater -> XML 즉, item_view를 연결하기 위해주는 역할을 함
    val glide : RequestManager // 이미지를 연결해주기 위해서 Glide 라이브러리 활용
): RecyclerView.Adapter<PostAdapter.ViewHolder>() { // 리사이클러뷰에 표시될 item_view를 생성하기 위해서 연결하기 위해서 상속받은 Adapter 클래스, ViewHolder 뷰와 연결하기 위한 Adapter
    // Adapter를 상속받아서 PostAdapter 클래스의 ViewHolder를 타입 파라미터로 넘겨받음(그래서 adapter를 만들시 같이 꼭 만들어줘야함), 그래서 자연스럽게 inner class로 정의한 ViewHolder를 사용할 수 있음
    // ViewHolder를 통해서 Post 객체로 받은 데이터에 연결할 View들을 정의하고 초기화함
    // POST 객체로 받을 데이터를 그에 맞는 View에 넣기 위해서 만든 것
    inner class ViewHolder(itemView : View):RecyclerView.ViewHolder(itemView) {
        // inner class를 사용, RecyclerView의 ViewHolder를 상속받음, POST 객체 데이터에 필요한 내용은 owner, image, content의 뷰를 보관함
        // ViweHolder를 상속받아서 필요한 메소드를 활용함
        val postOwner : TextView
        val postImage : ImageView
        val postContent : TextView
        init {
            postOwner = itemView.findViewById(R.id.post_owner)
            postImage = itemView.findViewById(R.id.post_img)
            postContent = itemView.findViewById(R.id.post_content)
        }
    }

    // ViewHolder를 상속 받아서 구현을 해야할 메소드를 아래와 같이 구현해 놓음
    // 이 메소드를 통해서 직접적으로 itemView에 데이터를 연결하는 역할을 함
    // 위에서 정의한 ViewHolder 클래스를 상속받음, 그를 통해서 item_view를 inflater를 통해서 연결을 해주고 이를 통해서 개별적으로 만들어둔 item_view를 생성하고 각각 owner,image,content 요소들을 연결지음
    // 그러면서 마지막에 item_view xml을 활용한 것을 바탕으로 해당 view를 리턴시킴
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ViewHolder {
        // itemView로 쓸 레이아웃을 ViewHolder를 통해서 연결시킴
        val view = inflater.inflate(R.layout.outstagram_item_view,
        parent, false)
        return ViewHolder(view)
    }

    // Post 클래스는 서버와 통신하여서 JSON 형태로 데이터를 계속해서 받고 그 받은 데이터는 postList라는 ArrayList에 POST 객체로써 데이터가 추가됨, 통신시 그렇게 보냄
    // 그리고 그런식으로 POST 객체 형태로 ArrayList에 받은 데이터만큼 쌓이게 됨
    override fun getItemCount(): Int {
        // 거기서 총 리스트 개수 리턴함
        return postList.size
    }

    // 위에서 View를 그리고 ViewHolder로 찾은 뒤 변수 초기화를 하였고, 그리고 데이터를 받아오는 것까지 함
    // 이제 이 메소드를 통해서 내부 클래스 ViewHolder에 각각 View들을 매개변수로 받은 뒤, 필요로 한 데이터를 연결해주면 됨
    // ArrayList를 통해서 position을 각각 찾음, 그리고 각각 View에 해당하는 데이터를 연결시켜서 나타나게 해 줌
    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        // holder로 잡고 있는 View에서 postList 즉 ArrayList에 저장된 각각 저장된 위치(position)를 받고 그 위치에서 post 객체에서 owner, content를 받음
        holder.postOwner.setText(postList.get(position).owner)
        holder.postContent.setText(postList.get(position).content)
        glide.load(postList.get(position).image).into(holder.postImage) // Glide를 위에서 정의해서 현재 Activity로 나타낼 것인데 여기서 postImage로 받은 Url로 View를 지정하고 로드를 함
    }
}
```

### 업로드 화면
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".OutStagramUploadActivity">

    <EditText
        android:id="@+id/content_input"
        android:layout_width="match_parent"
        android:layout_height="300dp"
        android:hint="내용을 작성해주세요"/>

    <TextView
        android:id="@+id/view_pictures"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_centerInParent="true"
        android:layout_marginBottom="16dp"
        android:gravity="center"
        android:background="#8C7D7D"
        android:text="사진 선택"
        android:textSize="40dp"/>

    <TextView
        android:id="@+id/upload_post"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_below="@+id/view_pictures"
        android:gravity="center"
        android:background="#8C7D7D"
        android:text="업로드"
        android:textSize="40dp"/>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="60dp"
        android:layout_alignParentBottom="true"
        android:orientation="horizontal">

        <TextView
            android:id="@+id/all_list"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#FFEB3B"
            android:textSize="20dp"
            android:text="전체"/>

        <TextView
            android:id="@+id/my_list"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#4CAF50"
            android:textSize="20dp"
            android:text="본인"/>

        <TextView
            android:id="@+id/upload"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#8BC34A"
            android:textSize="20dp"
            android:text="업로드"/>

        <TextView
            android:id="@+id/user_info"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#CDDC39"
            android:textSize="20dp"
            android:text="정보"/>

    </LinearLayout>



</RelativeLayout>
```

### OutStagramUpload.kt
```kotlin
package techtown.org.outstagram

import android.content.Intent
import android.net.Uri
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.provider.MediaStore
import kotlinx.android.synthetic.main.activity_out_stagram_upload.*
import kotlinx.android.synthetic.main.activity_out_stagram_upload.all_list
import kotlinx.android.synthetic.main.activity_out_stagram_upload.upload
import kotlinx.android.synthetic.main.activity_out_stagram_upload.user_info
import okhttp3.MediaType
import okhttp3.MultipartBody
import okhttp3.RequestBody
import retrofit2.Call
import retrofit2.Callback
import retrofit2.Response
import java.io.File

class OutStagramUploadActivity : AppCompatActivity() {

    lateinit var filePath : String // 업로드 버튼에서 바로 처리해주기 위해서 전역변수로 선언해서 사용함

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_out_stagram_upload)

        view_pictures.setOnClickListener{
            getPicture()
        }

        upload_post.setOnClickListener{
            uploadPost()
        }

        // 전체 버튼을 누르면 POSTList 액티비티로 넘어감
        all_list.setOnClickListener { startActivity(Intent(this, OutStagramPostListActivity::class.java))}
        // 업로드 버튼을 누르면 my_list 액티비티로 넘어감
        my_list.setOnClickListener { startActivity(Intent(this, OutStagramMyPostListActivity::class.java))}
        // 정보 버튼을 누르면 user_info 액티비티로 넘어가게 함
        user_info.setOnClickListener { startActivity(Intent(this, OutStagramUserInfo::class.java))}
    }

    fun getPicture() {
        // 사진을 앨범에서 선택하는 것은 현재 앱을 벗어나는 일을 처리하는 것이므로 인텐트 처리를 함
        val intent = Intent(Intent.ACTION_PICK)
        // 그 중에서 사진, 즉 앨범에 있는 사진에서 고르기 위해서 MediaStore를 처리해서 외부 저장소에서 선택하게 처리를 함
        intent.setData(MediaStore.Images.Media.EXTERNAL_CONTENT_URI)
        // 디렉토리가 image이므로 그 이하에서 고를 수 있게 확인함
        intent.setType("image/*")
        // 어떤 이미지를 받았는지에 대한 결과를 받아야하기 때문에 ForResult로 받아야함
        startActivityForResult(intent, 1000)
    }

    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        if (requestCode == 1000) { // 앨범까지 들어가는 인텐트 처리를 했음, 여기서 ForResult로 처리해서 해당 데이터를 1000코드와 함께 담고 있어서 이렇게 처리를 함
            val uri : Uri = data!!.data!!
            filePath = getImageFilePath(uri) // 인텐트 처리해서 전역변수로 선언한 값에다가 FilePath를 바로 할당해줌
        }
    }

    fun getImageFilePath(contentUri : Uri) : String {
        var columnIndex = 0 // Index를 적기 위한 변수
        // Projection은 걸러내기 위한 툴임, MediaStore.Images.Media.DATA를 걸러낸다는 뜻(이미지만을 체크)
        val projection = arrayOf(MediaStore.Images.Media.DATA)
        // cursor의 경우 리스트가 있을 때 그 중에서 하나하나 내려가는 것을 의미함, 1 <-(cursor), 이런식으로 인덱스든 리스트든 가리키고 있다는 커서, 가리키기 위해 있는 것
        // contentResolver, content를 관리하는 것 이것에 query를 요청함, contentUri와 projection을 넘겨줌, 여기서 위의 Uri와는 다름
        // contentUri와 contentResolver를 통해서 절대경로를 얻으려고 하는 것, 위의 uri는 상대경로임(실제 이미지 경로가 아님 다른 경로임)
        // 사진을 선택한 경로 Uri를 받고 그리고 Projection을 넘겨줘서 앨범에 있는 사진만을 체킹함
        val cursor = contentResolver.query(contentUri, projection, null, null, null)
        if(cursor!!.moveToFirst()) { // 커서를 첫번째로 이동시키고 column의 인덱스를 찾음
            // 여러가지 image중 MediaStore 구문 이하의 이미지를 찾음(실제 앱에 저장된 Storage에 접근해서 확인함)
            columnIndex = cursor.getColumnIndexOrThrow(MediaStore.Images.Media.DATA)
        }
        // 그리고 cursor에서 이미지를 찾은뒤 getString을 하게 된다면 절대경로가 나옴
        return cursor.getString(columnIndex)
    }

    // 업로드를 위한 함수
    fun uploadPost() {
        val file = File(filePath) // File 객체의 이미지가 있는 Uri를 받아서 넘김
        // POST로 올릴때 이미지와 content를 올리므로 처리가 필요한거고 API에서도 RequestBody로 만들었기 때문에 해당 처리를 함, 서버에다가 POST할때 데이터를 저장하기 위한 형식 결정
        // 그리고 MediaType은 RequestBody를 만들고 타입처리를 하는 것임, 근데 Image이므로 image/*에다가 file 즉 넘겨받은 Uri(찾은 파일)로 해당 이미지로 RequestBody를 만들고 처리를 함
        val fileRequestBody = RequestBody.create(MediaType.parse("image/*"), file) // 넘겨받은 Uri와 파일 객체를 요청을 함, 절대경로 파일
        // 서버에게 보낼때 image로 보내야하므로 Multipart로 아래와 같이 만듬
        val part = MultipartBody.Part.createFormData("image", file.name, fileRequestBody) // 이미지를 받아서 처리함, 이미지를 보낼때 한 번에 딱 보내는게 아니라서 MultiPart 처리를 하고 위에서 작성한 file과 body로 보냄
        val content = RequestBody.create(MediaType.parse("text/plain"), getContent()) // 입력한 내용을 받아서 처리함, 추가적으로 서버에 올릴 Content도 처리를 해 줌

        (application as MasterApplication).service.uploadPost(
            part, content // 위에서 File로 받은 부분에 대해서 이미지 Uri와 이미지 데이터를 처리받고, 입력한 내용을 받음, POST하기 위해서
        ).enqueue(object : Callback<Post>{ // 앞서 했던 Retrofit 서버 통신 처리
            override fun onFailure(call: Call<Post>, t: Throwable) {
                TODO("Not yet implemented")
            }

            override fun onResponse(call: Call<Post>, response: Response<Post>) {
                if(response.isSuccessful){
                    finish() // 종료시키고 이동
                    my_list.setOnClickListener { startActivity(Intent(this@OutStagramUploadActivity, OutStagramMyPostListActivity::class.java))}
                }
            }

        })
    }

    // content 내용을 받는 함수
    fun getContent() : String {
        return content_input.text.toString()
    }
}
```

### 유저 정보 화면
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".OutStagramUserInfo">

    <TextView
        android:id="@+id/logout"
        android:layout_width="match_parent"
        android:layout_height="40dp"
        android:layout_margin="32dp"
        android:text="로그아웃"
        android:textSize="20dp"
        android:textStyle="bold"
        android:gravity="center"
        android:background="#E30707"/>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="60dp"
        android:layout_alignParentBottom="true"
        android:orientation="horizontal">

        <TextView
            android:id="@+id/all_list"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#FFEB3B"
            android:textSize="20dp"
            android:text="전체"/>

        <TextView
            android:id="@+id/my_list"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#4CAF50"
            android:textSize="20dp"
            android:text="본인"/>

        <TextView
            android:id="@+id/upload"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#8BC34A"
            android:textSize="20dp"
            android:text="업로드"/>

        <TextView
            android:id="@+id/user_info"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#CDDC39"
            android:textSize="20dp"
            android:text="정보"/>

    </LinearLayout>

</RelativeLayout>
```

### OutStagramUserInfo.kt
```kotlin
package techtown.org.outstagram

import android.content.Context
import android.content.Intent
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import kotlinx.android.synthetic.main.activity_out_stagram_user_info.*

class OutStagramUserInfo : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_out_stagram_user_info)

        // 전체 버튼을 누르면 POSTList 액티비티로 넘어감
        all_list.setOnClickListener { startActivity(Intent(this, OutStagramPostListActivity::class.java))}
        // 업로드 버튼을 누르면 upload 액티비티로 넘어감
        upload.setOnClickListener { startActivity(Intent(this, OutStagramMyPostListActivity::class.java))}
        // 정보 버튼을 누르면 user_info 액티비티로 넘어가게 함
        user_info.setOnClickListener { startActivity(Intent(this, OutStagramUploadActivity::class.java))}

        // 로그아웃 버튼을 눌러서 로그아웃 처리 SharedPreference로 함
        logout.setOnClickListener {
            // Sharedpreference로 처리하고 Put을 해서 null로 넘겨버림, 그렇게 해서 로그아웃 처리를 함
            val sp = getSharedPreferences("login_sp", Context.MODE_PRIVATE)
            val editor = sp.edit()
            editor.putString("login_sp", "null")
            editor.commit()
            // Retrofit에서 header 인증 정보를 빼줘야 하기 때문에 Retrofit 생성함
            (application as MasterApplication).createRetrofit()
            // 로그아웃을 했으므로 현재 액티비티 종료함
            finish()
            // 로그인 액티비티로 넘어감, 로그아웃을 했으므로
            startActivity(Intent(this, LoginActivity::class.java))
        }
    }
}
```

### 내 POST 화면
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".OutStagramPostListActivity">

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/mypost_recyclerview"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"/>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="60dp"
        android:orientation="horizontal">

        <TextView
            android:id="@+id/all_list"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#FFEB3B"
            android:textSize="20dp"
            android:text="전체"/>

        <TextView
            android:id="@+id/my_list"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#4CAF50"
            android:textSize="20dp"
            android:text="본인"/>

        <TextView
            android:id="@+id/upload"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#8BC34A"
            android:textSize="20dp"
            android:text="업로드"/>

        <TextView
            android:id="@+id/user_info"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#CDDC39"
            android:textSize="20dp"
            android:text="정보"/>

    </LinearLayout>

</LinearLayout>
```

### OutStagramMyPostListActivity.kt
```kotlin
package techtown.org.outstagram

import android.content.Intent
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.ImageView
import android.widget.TextView
import androidx.recyclerview.widget.LinearLayoutManager
import androidx.recyclerview.widget.RecyclerView
import com.bumptech.glide.Glide
import com.bumptech.glide.RequestManager
import kotlinx.android.synthetic.main.activity_out_stagram_my_post_list.*
import kotlinx.android.synthetic.main.activity_out_stagram_my_post_list.my_list
import kotlinx.android.synthetic.main.activity_out_stagram_my_post_list.upload
import kotlinx.android.synthetic.main.activity_out_stagram_my_post_list.user_info
import retrofit2.Call
import retrofit2.Callback
import retrofit2.Response

class OutStagramMyPostListActivity : AppCompatActivity() {

    // 리사이클러뷰 사용하기 위한 변수 선언
    lateinit var myPostRecyclerView: RecyclerView
    lateinit var glide : RequestManager
    

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_out_stagram_my_post_list)

        // 리사이클러뷰 초기화
        myPostRecyclerView = mypost_recyclerview
        glide = Glide.with(this@OutStagramMyPostListActivity)
        createList()

        // 본인 버튼을 누르면 MyList 액티비티로 넘어감
        all_list.setOnClickListener { startActivity(Intent(this, OutStagramPostListActivity::class.java))}
        // 업로드 버튼을 누르면 upload 액티비티로 넘어감
        upload.setOnClickListener { startActivity(Intent(this, OutStagramMyPostListActivity::class.java))}
        // 정보 버튼을 누르면 user_info 액티비티로 넘어가게 함
        user_info.setOnClickListener { startActivity(Intent(this, OutStagramUploadActivity::class.java))}
    }

    fun createList() { // get을 해서 내가 올린 Post를 보기 위한 함수
        (application as MasterApplication).service.getUserPostList().enqueue(
            object : Callback<ArrayList<Post>>{
                override fun onFailure(call: Call<ArrayList<Post>>, t: Throwable) {

                }

                override fun onResponse(
                    call: Call<ArrayList<Post>>,
                    response: Response<ArrayList<Post>>
                ) {
                    if(response.isSuccessful) {
                        val myPostList = response.body()
                        // 성공적으로 통신을 해서 데이터를 받았을 때 보여주기 위해서 어댑터 설정을 함
                        val adapter = MyPostAdapter(
                            myPostList!!,
                            LayoutInflater.from(this@OutStagramMyPostListActivity),
                            glide
                        )
                        myPostRecyclerView.adapter = adapter
                        myPostRecyclerView.layoutManager = LinearLayoutManager(this@OutStagramMyPostListActivity)
                    }
                }

            }
        )
    }
}

class MyPostAdapter(
    var postList: ArrayList<Post>, // Post 리스트로 그릴 데이터 클래스를 넘김 ArrayList에 생성함, 데이터를 받음
    val inflater: LayoutInflater, // LayoutInflater -> XML 즉, item_view를 연결하기 위해주는 역할을 함
    val glide : RequestManager // 이미지를 연결해주기 위해서 Glide 라이브러리 활용
): RecyclerView.Adapter<MyPostAdapter.ViewHolder>() { // 리사이클러뷰에 표시될 item_view를 생성하기 위해서 연결하기 위해서 상속받은 Adapter 클래스, ViewHolder 뷰와 연결하기 위한 Adapter
    // Adapter를 상속받아서 PostAdapter 클래스의 ViewHolder를 타입 파라미터로 넘겨받음(그래서 adapter를 만들시 같이 꼭 만들어줘야함), 그래서 자연스럽게 inner class로 정의한 ViewHolder를 사용할 수 있음
    // ViewHolder를 통해서 Post 객체로 받은 데이터에 연결할 View들을 정의하고 초기화함
    // POST 객체로 받을 데이터를 그에 맞는 View에 넣기 위해서 만든 것
    inner class ViewHolder(itemView : View): RecyclerView.ViewHolder(itemView) {
        // inner class를 사용, RecyclerView의 ViewHolder를 상속받음, POST 객체 데이터에 필요한 내용은 owner, image, content의 뷰를 보관함
        // ViweHolder를 상속받아서 필요한 메소드를 활용함
        val postOwner : TextView
        val postImage : ImageView
        val postContent : TextView
        init {
            postOwner = itemView.findViewById(R.id.post_owner)
            postImage = itemView.findViewById(R.id.post_img)
            postContent = itemView.findViewById(R.id.post_content)
        }
    }

    // ViewHolder를 상속 받아서 구현을 해야할 메소드를 아래와 같이 구현해 놓음
    // 이 메소드를 통해서 직접적으로 itemView에 데이터를 연결하는 역할을 함
    // 위에서 정의한 ViewHolder 클래스를 상속받음, 그를 통해서 item_view를 inflater를 통해서 연결을 해주고 이를 통해서 개별적으로 만들어둔 item_view를 생성하고 각각 owner,image,content 요소들을 연결지음
    // 그러면서 마지막에 item_view xml을 활용한 것을 바탕으로 해당 view를 리턴시킴
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ViewHolder {
        // itemView로 쓸 레이아웃을 ViewHolder를 통해서 연결시킴
        val view = inflater.inflate(R.layout.outstagram_item_view,
            parent, false)
        return ViewHolder(view)
    }

    // Post 클래스는 서버와 통신하여서 JSON 형태로 데이터를 계속해서 받고 그 받은 데이터는 postList라는 ArrayList에 POST 객체로써 데이터가 추가됨, 통신시 그렇게 보냄
    // 그리고 그런식으로 POST 객체 형태로 ArrayList에 받은 데이터만큼 쌓이게 됨
    override fun getItemCount(): Int {
        // 거기서 총 리스트 개수 리턴함
        return postList.size
    }

    // 위에서 View를 그리고 ViewHolder로 찾은 뒤 변수 초기화를 하였고, 그리고 데이터를 받아오는 것까지 함
    // 이제 이 메소드를 통해서 내부 클래스 ViewHolder에 각각 View들을 매개변수로 받은 뒤, 필요로 한 데이터를 연결해주면 됨
    // ArrayList를 통해서 position을 각각 찾음, 그리고 각각 View에 해당하는 데이터를 연결시켜서 나타나게 해 줌
    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        // holder로 잡고 있는 View에서 postList 즉 ArrayList에 저장된 각각 저장된 위치(position)를 받고 그 위치에서 post 객체에서 owner, content를 받음
        holder.postOwner.setText(postList.get(position).owner)
        holder.postContent.setText(postList.get(position).content)
        glide.load(postList.get(position).image).into(holder.postImage) // Glide를 위에서 정의해서 현재 Activity로 나타낼 것인데 여기서 postImage로 받은 Url로 View를 지정하고 로드를 함
    }
}
```