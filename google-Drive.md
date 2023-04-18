# 가상화 및 설치
python3 -m venv .venv  
source .venv/bin/activate

pip install django

# 프로젝트 생성 
django-admin startproject GoogleDriveClone
cd GoogleDriveClone     

python manage.py startapp accounts

# Setting
- setting.py
'accounts.apps.AccountsConfig'

- urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('account/', include('accounts.urls'))
]

# account application
- views.py
def user_login(request):
    return HttpResponse("You are logged in")

- urls.py
from django.urls import path
from . import views

app_name = 'accounts'

urlpatterns = [
    path('login/', views.user_login, name = 'login')
]





