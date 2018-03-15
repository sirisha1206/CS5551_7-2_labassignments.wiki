## Welcome to ASE Lab Assignment 4 WIKI page!!!

Name: Naga Sirisha Sunkara

ClassId: 40

Technical Partner Name: Vinay Santhosham

Technical Partner ClassId: 32

LabId : 7-2

Professor: Yugi Lee

# Task

The objective of this assignment is to create an ionic mashup application with two webservices.

## 1) The following screenshot is Login Page for the ionic application

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7322.PNG)

## 2) The following screenshot is Login Page with error message when wrong credentials entered.

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7323.PNG)

## 3) The following screenshot is Login Page with success message when correct credentials entered.

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7327.PNG)

## 4) Code Snippet for login page implementation.

`var LoginPage = (function () {
    function LoginPage(navCtrl, navParams, alertCtrl) {
        this.navCtrl = navCtrl;
        this.navParams = navParams;
        this.alertCtrl = alertCtrl;
    }
    LoginPage.prototype.ionViewDidLoad = function () {
        console.log('ionViewDidLoad LoginPage');
    };
    LoginPage.prototype.signInUser = function () {
        var localuname = localStorage.getItem('username');
        var localpwd = localStorage.getItem('password');
        if (this.user.value == localuname && this.password.value == localpwd) {
            this.navCtrl.push(__WEBPACK_IMPORTED_MODULE_2__main_main__["a" /* MainPage */]);
        }
        else {
            var alert_1 = this.alertCtrl.create({
                title: 'Login unsuccessful!',
                subTitle: 'Username or Password incorrect!!',
        console.log(this.user.value, this.password.value);`_['OK']            })

## 5) The following screenshot displays Register Page

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7324.PNG)


## 6) The following screenshot displays Register Page with credentials.

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7325.PNG)


## 7) The following screenshot displays Register page with error when wrong password is confirmed.

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7326.PNG)


## 8) The following screenshot displays Register page with success message.

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7327.PNG)

## 9) Code Snippet for Registration page implementation.

`var RegisterPage = (function () {
    function RegisterPage(navCtrl, navParams, alertCtrl) {
        this.navCtrl = navCtrl;
        this.navParams = navParams;
        this.alertCtrl = alertCtrl;
    }
    RegisterPage.prototype.ionViewDidLoad = function () {
        console.log('ionViewDidLoad RegisterPage');
    };
    RegisterPage.prototype.registerUser = function () {
        if (this.password.value == this.cpassword.value) {
            localStorage.setItem('username', this.user.value);
            localStorage.setItem('emailId', this.email.value);
            localStorage.setItem('password', this.password.value);
            localStorage.setItem('confirmpassword', this.cpassword.value);
            var alert = this.alertCtrl.create({
                title: 'Registration successful!',
                subTitle: 'You are registered as ' + this.user.value,
                buttons: ['OK']
            });
            alert.present();
            this.navCtrl.push(__WEBPACK_IMPORTED_MODULE_2__login_login__["a" /* LoginPage */]);
        }
        else {
            var alert = this.alertCtrl.create({
                title: 'Registration unsuccessful!',
                subTitle: 'Password and Confirm password does not match',
                buttons: ['OK']
            });`

## 10) The following screenshot displays Home page which was implemented using FourSquare and Google Maps Plugins (used in project).

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7328.PNG)

## 11) Code snippet of Home Page implementation.

`var HomePage = (function () {
    function HomePage(navCtrl, alertCtrl) {
        this.navCtrl = navCtrl;
        this.alertCtrl = alertCtrl;
    }
    HomePage.prototype.signIn = function () {
        this.navCtrl.push(__WEBPACK_IMPORTED_MODULE_2__login_login__["a" /* LoginPage */]);
    };
    HomePage.prototype.register = function () {
        this.navCtrl.push(__WEBPACK_IMPORTED_MODULE_3__register_register__["a" /* RegisterPage */]);
    };
    HomePage = __decorate([
        Object(__WEBPACK_IMPORTED_MODULE_0__angular_core__["m" /* Component */])({
            selector: 'page-home',template:/*ion-inline-start:"C:\Users\Sirisha Sunkara\Desktop\Spring18\ASE\Ionic\Lab4\src\pages\home\home.html"*/'<ion-header>\n  <ion-navbar>\n    <ion-title>\n      Lab 4\n    </ion-title>\n  </ion-navbar>\n</ion-header>\n\n<ion-content padding>\n    <div class="row">\n        \n        <div class="col">\n              <button block ion-button (click)="signIn()" round>LOGIN</button>\n        </div>\n        <div class="col">\n              <button block ion-button (click)="register()" round> REGISTER</button>\n        </div>\n    </div>\n \n</ion-content>'/*ion-inline-end:"C:\Users\Sirisha Sunkara\Desktop\Spring18\ASE\Ionic\Lab4\src\pages\home\home.html"*/
        }),
        __metadata("design:paramtypes", [__WEBPACK_IMPORTED_MODULE_1_ionic_angular__["f" /* NavController */], __WEBPACK_IMPORTED_MODULE_1_ionic_angular__["a" /* AlertController */]])
    ], HomePage);
    return HomePage;
}());`

## 12) The following screenshot displays logging out of the application.

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7329.PNG) 

# Performance:

## 13) The following screenshot displays performance of application page in yslow

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/Yslow.PNG)


## 14) The following screenshot displays implementation of cordova plugins.

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/plugin.JPG)

# Testing:

## 15) The following screenshot displays test cases using Karma.

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/karma.PNG)


Source Code for the application:

https://github.com/sirisha1206/CS5551_7-2_labassignments/tree/master/Lab4/Source
