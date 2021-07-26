# POST List
- 사용자가 올린 POST, 서버에 저장된 POST를 모두 나타낸 화면

## POSTList 화면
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
        android:layout_height="match_parent">

    </androidx.recyclerview.widget.RecyclerView>

</LinearLayout>
```
- POST List를 RecyclerView를 활용하여 보여줄 것이므로 각각 POST를 보여줄 ItemView가 필요함
- 이 ItemView는 작성자, 이미지, 내용으로 구성되어 있고 서버와 통신하여 데이터 집합을 각각의 개별 아이템 단위로 구성하여 화면에 출력해줌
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

## Post.kt
- POST로 받을 내용에 대한 객체 클래스를 구현함
```kotlin
package techtown.org.outstagram

import java.io.Serializable

class Post(
    val owner : String? = null, // 작성자
    val content : String? = null, // 내용
    val image : String? = null // 이미지 URL 가져옴
): Serializable
```

## OutstagramPostListActivity.kt
- 이제 RecyclerView를 연결해준 메인 파일에서 Adatper를 만들어 구현하고 ArrayList로 위에서 만든 POST 클래스 객체를 활용하여 데이터를 받아서 연결해서 보여줌
- RecyclerView.Adapter를 상속받고 Adapter에서 inner class로 ViewHolder를 선언하고 itemView를 지정할 ViewHolder를 만듬, 그리고 이것을 generic 타입으로 만듬
- 그리고 데이터를 보여줄 View들을 각각 초기화하고 Adapter 사용을 위한 메소드를 오버라이딩함
- 오버라이딩 한 함수를 통해 RecyclerView에 데이터를 연결하고 각각 필요한 View에 맞춰서 연결지어서 보여줌
```kotlin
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
- 우선 위처럼 Adapter와 RecyclerView에 데이터를 연결하기 위한 세팅을 마친 후 이전에 사용했던 RetrofitService에서 API 요청을 위한 통신을 추가함
```kotlin
@GET("/instagram/post/list/all/")
fun getAllPosts():Call<ArrayList<Post>>
```
- Adapter 설정, RetrofitService 추가까지 완료했다면 이제 해당 뷰에 있는 RecyclerView에 본격적으로 연결을 함
- Post 객체를 Callback을 받게 RetrofitService에 요청을 하고 이 응답이 정상적으로 했을 때 RecyclerView를 불러와서 adapter에 이를 통해서 연결지어주면 됨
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
## 추가
- 마지막으로 추가적인 부분인데 로그인과 가입하기 화면에서 성공적으로 가입과 로그인처리가 되었을 때 POSTList를 확인하는 즉 로그인 가입하기 이후 메인화면이기 때문에 해당 화면으로 넘어가게끔 인텐트 처리를 해 줌
```kotlin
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
										// 가입 성공이후 POSTList 화면으로 넘어감
                    activity.startActivity(
                        Intent(activity, OutStagramPostListActivity::class.java)
                    )
                }
            }

        })
    }
```
```kotlin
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
												// 로그인 성공한 이후 POSTList로 넘어감
                        startActivity(
                            Intent(this@LoginActivity, OutStagramPostListActivity::class.java)
                        )
                    }

                }

            })
        }

    }
```