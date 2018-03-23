**# Sử dụng @Output truyền dữ liệu từ thằng component con sang  component thằng cha**
B1: Đầu tiên import Output,EventEmitter từ thằng con
   Cú pháp: import {Output, EventEmitter } from '@angular/core';
B2:Tiến hành tạo ra 1 Output có cái key do bản thân tự đặt
   vd:@Output('txtFullName')
B3:Sau đó cần 1 biến để gữi dữ liệu ra bên ngoài
   vd:onHandleFullName = new EventEmitter<string>();
B4:Xử lý khi nhấn vào 1 cái button thì gữi dữ liệu ra ngoài
   vd:onSubmitForm(){
         this.onHandleFullName = new EventEmitter<string>();
                  }
B5: khai báo ngoài thằng component cha cú pháp của file html
     (txtFullName) = "onGetFullName($event)"
B6: Xử lý trong thằng component thằng cha
     Phải tạo 1 biến chứa public txtFullName : string;
     onGetFullName(value){
          this.txtFullName = value;
}

