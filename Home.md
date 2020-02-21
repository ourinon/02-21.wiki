# Chapter 1.
templates 회원 가입 페이지 만들기.

This is a normal paragraph:

    def register(request):
        return render(request, 'register.html')

end code block

전체적인 틀은 project urls.py 에서 app에 있는 urls.py 경로를 설정하고

app에있는 urls.py는 그 app에 있는 view.py에 함수를 호출한다.

pro urls.py -> app urls.py -> app view.py - > html

데이터를 전달하는 방법은 post, get 방식이있다.

This is a normal paragraph:

    <form method="POST" action=".">

end code block

 django 에서 form을 사용하려면 무조건
 
 {% csrf_token %} 을 삽입해야한다.

This is a normal paragraph:

     from django.shortcuts import render
    from .models import Fcuser
    from django.http import HttpResponse

    def register(request):
         if request.method == 'GET':
              return render(request, 'register.html')
         elif request.method == 'POST':
              username = request.POST.get['username', 'None']
              password = request.POST.get['password', 'None']
              re_password = request.POST.get['re-password', 'None']

             # if password != re_password:
                  # return HttpResponse('비밀번호가 다릅니다!')

              res_data = {}
               if not (username and password and re_password):
                   res_data['error'] = '모든 값을 입력해야합니다.'
              else password != re_password:
                   res_data['error'] = '비밀번호가 다릅니다.'
              elif:
                  fcuser = Fcuser(
                  username=username,
                  password=password
              )

              fcuser.save()

              return render(request, 'register.html')

end code block

Models의 class를 호출해서 객체를 생성한다.

비밀번호 암호화해서 표현하는법.

This is a normal paragraph:

    from django.contrib.auth.hashers import make_password

    password=make_password(password)

end code block

## Chapter 2.

static 파일

settings.py에다 static 경로 설정하기

This is a normal paragraph:

    STATICFILES_DIRS = [
        os.path.join(BASE_DIR, 'static'),
    ]

end code block

html 에서

This is a normal paragraph:

    <link rel="stylesheet" href="/static/bootstrap.min.css" />

end code block

16. 기능만들기:로그인

 Cookie 는 일종의 저장소이다.

This is a normal paragraph:

    from djnago.contrib.auth.hashers import check_password

     res_data = {}
 
     fcuser = Fcuser.objects.get(username=username)
     if check_password(password, fcuser.password):
        pass
        #비밀 번호가 일치, 로그인처리
     else:
          res_data['error'] = '비밀번호를 틀렸습니다.'

     return render(request, 'loginhtml', res_data )

end code block

  첫번째의 있는 username은 filed에 있는 것이고 

  두번째의 있는 username은 사용자 입력으로 인해 받은것이다

17. 세션을 이용하기

This is a normal paragraph:

    from django.shortcuts import redirect

    def home(request):
        user_id = request.session.get('user')

            if user_id:
                fcuser = Fcuser.objects.get(pk=user_id)
                return HttpResponse(fcuser.username)        

              return HttpResponse('Home')

        request.session['user'] = fcuser.id

        return redirect('/') # home으로 설정 '/'

end code block

18. session의 이해

session은 브라우저의 Cookies안에 저장되어있다.
 
session은 클라이언트가 식별할수있는 기준이 될수있다.

주로 로그인을 할때 사용된다. (보안에 좋기때문)

로그아웃 로직

This is a normal paragraph:

    def logout(request):
        if request.session,get('user'):
            del(request.session['user'])

        return redirect('/')

end code block
