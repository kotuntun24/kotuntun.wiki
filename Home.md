?php
<html lang="en" class="IsMobile">
 <head> 
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8"> 
  <title>777GoBet!</title> 
  <meta name="googlebot" content="NOODP"> 
  <meta name="keywords" content=""> 
  <meta name="description" content=""> 
  <meta name="HandheldFriendly" content="true"> 
  <meta name="MobileOptimized" content="375"> 
  <meta name="viewport" content="width=device-width, initial-scale=1.0, minimum-scale=1.0, maximum-scale=1.0, user-scalable=no"> 
  <meta name="apple-mobile-web-app-capable" content="yes"> 
  <meta name="apple-mobile-web-app-status-bar-style" content="black"> 
  <!-- For iPad with high-resolution Retina display running iOS ≥ 7: --> 
  <link rel="apple-touch-icon-precomposed" sizes="152x152" href="/assets/images/png/icon/appIcon_152.png"> 
  <!-- For iPhone with high-resolution Retina display running iOS ≥ 7: --> 
  <link rel="apple-touch-icon-precomposed" sizes="120x120" href="/assets/images/png/icon/appIcon_120.png"> 
  <!-- For iPhone 4+ with high-resolution Retina display: --> 
  <link rel="apple-touch-icon-precomposed" sizes="114x114" href="/assets/images/png/icon/appIcon_114.png"> 
  <!-- For the iPad mini and the first- and second-generation iPad on iOS ≥ 7: --> 
  <link rel="apple-touch-icon-precomposed" sizes="76x76" href="/assets/images/png/icon/appIcon_76.png"> 
  <!-- For first-generation iPad: --> 
  <link rel="apple-touch-icon-precomposed" sizes="72x72" href="/assets/images/png/icon/appIcon_72.png"> 
  <!-- For non-Retina iPhone, iPod Touch, and Android 2.1+ devices: --> 
  <link rel="apple-touch-icon-precomposed" href="/assets/images/png/icon/appIcon_57.png"> 
  <link rel="stylesheet" type="text/css" href="/assets/css/app.css"> 
  <link rel="stylesheet" type="text/css" href="/assets/css/GlobalPage.css"> 
  <link rel="stylesheet" type="text/css" href="/assets/css/Sports.css"> 
  <!--   --> 
  <!--  --> 
  <!--   --> 
  <!--   --> 
  <!--   --> 
  <!--   --> 
  <script>
 var $j = jQuery.noConflict();
// $j is now an alias to the jQuery function; creating the new alias is optional.
 //$j(document).ready(function() {
//		   
//	});
	window.addEventListener('load', function() {
		setTimeout(scrollTo, 0, 0, 1);
	}, false);
</script> 
 </head> 
 <!--body id="documentBody" class="notlogged en smallScreen" data-gr-c-s-loaded="true"--> 
 <!--body id="documentBody" class="loggedin en isHome" data-gr-c-s-loaded="true"--> 
 <!--body id="documentBody" class="en footerBettingVisible loggedin isHome" data-gr-c-s-loaded="true"--> 
 <body id="documentBody" class="loggedin en smallScreen" data-gr-c-s-loaded="true"> 
  <!--body id="documentBody" class="en loggedin smallScreen blinkBetslip" data-gr-c-s-loaded="true"--> 
  <!-- BODY START --> 
  <div id="RealityCheckBlock" class="popup"></div> 
  <div class="panel-top-inner"></div> 
  <header id="headerNav" class="main_header main-nav-animate content-min-width  has_clock  "> 
   <div id="headerInformer" class="c-header-informer"> 
    <div class="c-header-informer__box"> 
     <div id="headerInformerContent" class="c-header-informer__content"></div> 
    </div> 
   </div> 
   <!-- 서브 시간 부분 <div id="time">03:48:32 (GMT)</div>--> 
   <script language="javascript">
<!--
	var WebClock = function(){
	this.drawTarget = "time";

	//�ㅼ젙 ��
	this.strWeek =  ["<font color='red'>Sun</font>",
					"<font color='#A9A9A9'>Mon</font>",
					"<font color='#A9A9A9'>Tue</font>",
					"<font color='#A9A9A9'>Wed</font>",
					"<font color='#A9A9A9'>Thu</font>",
					"<font color='#A9A9A9'>Fri</font>",
					"<font color='steelblue'>Sat</font>"];

	var _year, _month, _day, _hours, _minutes, _seconds, _cnt = 0;
	
	this.start = function(){
		
		var now = new Date(_year, _month, _day, _hours, _minutes, _seconds);
		now.setSeconds(now.getSeconds() + _cnt);

		var year = now.getFullYear();
		var month = now.getMonth() + 1;
		var day = now.getDate();
		var hours = now.getHours();
		var minutes = now.getMinutes();
		var seconds = now.getSeconds();
		var strAmPm = hours < 12 ? "<font color='orangered'>AM</font>" : "<font color='skyblue'>PM</font>";
		
		hours = hours > 12 ? hours - 12 : hours;
		hours = hours == 0 ? hours + 12 : hours;
		hours = hours < 10 ? "0" + hours : hours;
		minutes = minutes < 10 ? "0" + minutes : minutes;
		seconds = seconds < 10 ? "0" + seconds : seconds;
		
		this.layerTime.innerHTML = hours + ":" + minutes + ":" + seconds + "&nbsp;";
		this.layerAmPm.innerHTML = strAmPm + "&nbsp;&nbsp;";
		//this.layerCalendar.innerHTML = year + "." + month + "." + day + " " + this.strWeek[now.getDay()];		
		this.layerCalendar.innerHTML = day + "/" + month + "/" + year + " " + this.strWeek[now.getDay()] + " ";		

		_cnt++;
		setTimeout(function(){oWebClock.start();}, 1000);
	};
	
	this.init = function(){
		this.layerTime = document.createElement("span");
		//this.layerTime.className = "f_bold navi_time";
		this.layerAmPm = document.createElement("span");
		//this.layerAmPm.style.fontSize = "0.9em";
		this.layerCalendar = document.createElement("span");
		
		var layerTarget = document.getElementById(this.drawTarget);
		//layerTarget.className = "navi_sub_time p_right_50";
		layerTarget.appendChild(this.layerTime);
		layerTarget.appendChild(this.layerAmPm);				
		layerTarget.appendChild(this.layerCalendar);

		// �쒕쾭 �쒓컙 �ㅼ젙
		_year = 2018;
		_month = 10;
		_day = 4;
		_hours = 9;
		_minutes = 23;
		_seconds = 18;

		this.start();
	};
};
var oWebClock = new WebClock();
if(document.all){
	window.attachEvent("onload", function(){oWebClock.init();});
}else{
	window.addEventListener("load", function(){oWebClock.init();}, false);
};

//-->
</script> 
   <div id="time">
    <span>09:23:18&nbsp;</span>
    <span><font color="orangered">AM</font>&nbsp;&nbsp;</span>
    <span>4/11/2018 <font color="red">Sun</font> </span>
    <span>09:23:18&nbsp;</span>
    <span><font color="orangered">AM</font>&nbsp;&nbsp;</span>
    <span>4/11/2018 <font color="red">Sun</font> </span>
   </div> 
   <!-- 서브 시간 끝-- --> 
   <div class="loggedin main_header_area" id="loggedUserHeader"> 
    <!-- <div class="region left"><a id="callMenu" class="lnk_btn nav_menu_btn" href="javascript:$j('html').addClass('prepareMenuTransition fixedMenuEnabled');"><span class="mobileHome"></span></a></div> --> 
    <div class="region middle has_logo"> 
     <h1 class="header_logo"><a href="/#" class="js-logo-redirection">10bet</a></h1>
    </div> 
    <div class="region right userData"> 
     <div class="c-breakdown-header"> 
      <a href="/Member/MemberBetsHistory.asp" class="c-breakdown-header__link c-breakdown-header__link--separated"><span class="c-breakdown-header__bets"><img src="/Assets/images/lv/1.jpg" align="absmiddle" width="20">My Bets</span></a> 
      <a href="/Banking/bankingDeposit.asp" id="breakdownTrigger" class="c-breakdown-header__link c-breakdown-header__link--separated"><span id="breakdownTotalBalance" class="c-breakdown-header__balance">50000000 $</span></a> 
      <a href="javascript:goBonus();" class="c-breakdown-header__link c-breakdown-header__link--separated"><span id="breakdownTotalBalance" class="c-breakdown-header__Bonus">648 P</span></a> 
      <a href="/login/logout.asp" class="c-breakdown-header__link"><span class="iconlogoff3"></span></a> 
     </div> 
    </div> 
   </div> 
  </header> 
  <div id="content-main" class="content-main"> 
   <div class="content-main-inner content-width"> 
    <div id="panels-right-holder" class="panel-right panel-side panel-animate panel-side-hidden"> 
     <div class="panel-heading panel-heading-right panel-heading-none">
      <span class="panel-heading-text"></span> 
      <a class="lnk_btn" href="javascript: void(0);" onclick="Application.getRightPanel().toggle();"> 
       <div class="panel-heading-icon icon panel-heading-icon-l"></div> </a> 
     </div> 
     <div class="panel-right-inner"></div> 
    </div> 
    <div id="panels-left-holder" class="panel-left panel-side panel-animate panel-side-hidden"> 
     <div class="panel-heading panel-heading-left panel-heading-none">
      <span class="panel-heading-text"></span> 
      <a class="lnk_btn" href="javascript: void(0);" onclick="Application.getLeftPanel().toggle();"> 
       <div class="panel-heading-icon icon panel-heading-icon-r"></div> </a> 
     </div> 
     <div class="panel-left-inner"></div> 
    </div> 
    <div id="pagesWrapper" role="main" class="panel-center main-nav-animate content"> 
     <div id="panel-center-inner" class="panel-center-inner"> 
      <section id="information" class="page current page  HTMLBlock HTMLBlock"> 
       <div id="tabsholder_home" class="tab_switch_block tabSwitch"> 
        <a href="/Game/Sports.asp?gType=SMP" id="WinXLose" class="live "><span>1X2</span></a> 
        <a href="/Game/Sports.asp?gType=Handicap" id="Handicap" class="passive "><span>Handicap</span></a> 
        <a href="/Game/Sports.asp?gType=special" id="Special" class="passive "><span>Special</span></a> 
        <a href="/Game/Sports.asp?gType=Mix" id="AllCombo" class="passive "><span>Combo</span></a> 
        <a href="/Game/SportsResults.asp?gType=Result" id="Result" class="passive "><span>Results</span></a> 
       </div> 
       <!--                        <div id="quickNavigationWrap" class="quick_nav_block">
                            <div id="quickNavigationSlider" class="slider">
                                <div id="quickNavigationSlider-items" class="slider-items">
                                <span class="" style="padding-left: 5px; padding-right: 5px;">
                                   <a href="/Main.asp?gType=WinXLose" >
                                      <div class="title">1X2</div>
                                   </a>
                                </span>
                                <span class="" style="padding-left: 5px; padding-right: 5px;">
                                   <a href="/Main.asp?gType=Handicap" >
                                      <div class="title">Handicap</div>
                                   </a>
                                </span>
                                <span class="" style="padding-left: 5px; padding-right: 5px;">
                                   <a href="/Main.asp?gType=Special" >
                                      <div class="title">Special</div>
                                   </a>
                                </span>
                                <span class="" style="padding-left: 5px; padding-right: 5px;">
                                   <a href="/Main.asp?gType=AllCombo" >
                                      <div class="title">All Combo</div>
                                   </a>
                                </span>
                                </div>
                            </div>
                            <input id="quickNavigationSlider-selectedPage" class="slider-selectedPage" type="hidden" value="1">
                            <div id="quickNavigationSlider-pagination" class="slider-pagination"></div>
                        </div>--> 
       <script type="text/javascript">
					  function openSettingsBlock(id, event, obj) {
						  event.preventDefault();
					  
						  var item = $j('#' + id);
					  
						  if (item.hasClass('opened')) {
							  item.hide().removeClass('opened');
							  obj.find('span.icon').removeClass('arrow_up').addClass('arrow_down');
						  } else {
							  item.show().addClass('opened');
							  obj.find('span.icon').removeClass('arrow_down').addClass('arrow_up');
						  }
					  };
					  
				   </script> 
       <div id="" class="staticContentPage"> 
        <h3 class="heading sectionHeading plainHeading"><a id="back_btn" class="back_btn" zonclick="" href="javascript:history.back()"><span class="icon icon_arrow-l"></span></a><span>Notice</span></h3> 
        <a href="javascript:;" class="heading sectionSubHeading openable" onclick="openSettingsBlock('faq-questions-1',event,$j(this));"> <span> <font color="white">[Notice]</font>777 gobet တြင္ ေငြသြင္းရမည့္ BANK ACCOUNTS မ်ား</span> <span class="icon arrow_down"> 
          <!-- --> </span> </a> 
        <div id="faq-questions-1" class="retractable-content opened"> 
         <p><strong>&nbsp; &nbsp; &nbsp;မဂၤလာပါရွင့္</strong></p>
         <div>
          <strong>&nbsp; 777gobetတြင္ေငြသြင္းနည္း&nbsp;</strong>
         </div>
         <div>
          <strong>&nbsp; &nbsp; &nbsp;အေကာင့္နာမည္ (Mr.Jung Jung Tark )</strong>
         </div>
         <div>
          <strong>&nbsp;<span style="font-size: 9pt;">&nbsp;</span><span style="font-size: 9pt;">KBZ&nbsp; 188 3011 8800 4068 01&nbsp; (JUNG JUNG TARK)</span></strong>
         </div>
         <div>
          <strong>&nbsp;</strong>
         </div>
         <div>
          <strong>&nbsp;CB&nbsp; &nbsp; 004 5600 5000 20 777&nbsp; &nbsp;(JUNG JUNG TARK)</strong>
         </div>
         <div>
          <strong>&nbsp;</strong>
         </div>
         <div>
          <strong>&nbsp;AYA&nbsp; &nbsp;0114 1190 1000 1313&nbsp; &nbsp;(JUNG JUNG TARK)</strong>
         </div>
         <div>
          <strong>&nbsp; &nbsp;&nbsp;ေငြသြင္းပါက Descriptionတြင္ idnameထည့္ေပးပါရန္&nbsp;</strong>
         </div>
         <div>
          <strong>&nbsp; &nbsp;</strong>
         </div>
         <div>
          <strong>&nbsp;MPT/OOREDOO 09972231110 (viber 0r sms)</strong>
         </div>
         <div>
          <strong>&nbsp; &nbsp;&nbsp;ေပးပို႔ရမည္ပံုစံ idname &gt; pin code &gt;&nbsp;ေငြပမာဏ&nbsp;ျပည့္စံုစြာပို႕ေပးပါရန္&nbsp;</strong>
         </div>
         <div>
          <strong>MPT~OOREDOO&nbsp;ေငြျဖည့္ကဒ္နွင့္&nbsp;ေငြသြင္းကစားပါက 25%ျဖတ္ပါသည္</strong>
         </div>
         <div>
          <strong>&nbsp;ေငြသြင္းျပီး 1မိနစ္အတြင္းအေကာင့္တြင္းသို႕ေငြျပန္ေတာင္းလို႔ရပါသည္၊၊</strong>
         </div>
         <div>
          <strong><br></strong>
         </div>
         <strong><strong><p></p> </strong></strong>
        </div>
        <strong><strong> <a href="javascript:;" class="heading sectionSubHeading openable" onclick="openSettingsBlock('faq-questions-2',event,$j(this));"> <span> <font color="white">[Notice]</font>ကိုယ္စာလွယ္ေလွ်ာက္ထားနိုင္ျခင္း</span> <span class="icon arrow_down"> 
            <!-- --> </span> </a> 
          <div id="faq-questions-2" class="retractable-content opened"> 
           <p><strong>ကိုယ္စာလွယ္ေလွ်ာက္ထားနိုင္ျခင္း</strong></p>
           <div>
            <strong>&nbsp; &nbsp;&nbsp;</strong>
           </div>
           <div>
            <strong>&nbsp; &nbsp;777gobetနွင့္လက္တြဲ ကိုယ္စာလွယ္ျပဳလုပ္လိုပါက</strong>
           </div>
           <div>
            <strong>ေလွ်ာက္ထားနိုင္ပါသည္၊၊&nbsp;</strong>
           </div>
           <div>
            <strong>&nbsp; အေသးစိတ္သိရွိလိုပါက 09452100976,09974420133,09899011385ကို</strong>
           </div>
           <div>
            <strong>&nbsp;ေန႔လည္ 12:00 မွ 6:00 အတြင္း&nbsp;ေခၚဆိုေမးျမန္းနိုင္ပါသည္၊၊</strong>
           </div>
           <strong><strong><p></p> </strong></strong>
          </div><strong><strong> <a href="javascript:;" class="heading sectionSubHeading openable" onclick="openSettingsBlock('faq-questions-3',event,$j(this));"> <span> <font color="white">[Notice]</font>1x2 / HANDICAP/SPECIALကစားနည္း</span> <span class="icon arrow_down"> 
              <!-- --> </span> </a> 
            <div id="faq-questions-3" class="retractable-content opened"> 
             <p><strong></strong></p>
             <div>
              <strong>&nbsp; &nbsp;1x2 / HANDICAP/SPECIALကစားနည္း</strong>
             </div>
             <div>
              <strong>&nbsp;&nbsp;</strong>
             </div>
             <div>
              <strong>1x2&nbsp; &nbsp; &nbsp; &nbsp;- အနိုင္အရွဳံးသီးသန့္ကစားနည္း&nbsp;</strong>
             </div>
             <div>
              <strong>Handicap -Asiaအေျကာေပးကစားနည္းနွင့္ ဂိုးေပါင္းကစားနည္း</strong>
             </div>
             <div>
              <strong>Special&nbsp; &nbsp;-ပထမပိုင္းသီးသန္႔ကစားနည္းနွင့္အျခားေသာကစားနည္း</strong>
             </div>
             <div>
              <strong><br></strong>
             </div>
             <div>
              <strong>Max betting level1 - 300000&nbsp; (သံုးသိန္း)&nbsp; &nbsp; &nbsp; multi betting -100x</strong>
             </div>
             <div>
              <strong>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; level2 - 1000000 (ဆယ့္သိန္း)&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - 200x</strong>
             </div>
             <div>
              <strong>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; level3 - 3000000 (သိန္းသံုးရာ)&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;- 300x</strong>
             </div>
             <div>
              <strong>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; level4 - 5000000 (သိန္းငါးရာ)&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - 400x</strong>
             </div>
             <div>
              <strong>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; level5 - 10000000(သိန္းတစ္ေထာင္)&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -&nbsp;</strong>
             </div>
             <div>
              <strong>&nbsp;</strong>
             </div>
             <div>
              <strong>ေဆာ့ကစားနည္းအေသးစိတ္သိရွိလို႔ပါက - 09452100976,09974420133,09899011385&nbsp;</strong>
             </div>
             <div>
              <strong>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;24hr ဆက္သြယ္ေမးျမန္းနိုင္ပါသည္၊၊</strong>
             </div>
             <strong><strong><p></p> </strong></strong>
            </div><strong><strong> <a href="javascript:;" class="heading sectionSubHeading openable" onclick="openSettingsBlock('faq-questions-4',event,$j(this));"> <span> <font color="white">[Event]</font>Open Event</span> <span class="icon arrow_down"> 
                <!-- --> </span> </a> 
              <div id="faq-questions-4" class="retractable-content opened"> 
               <p><strong><font color="#fefe00" style="" size="4" face="tahoma"><b>Open Event</b></font><strong></strong></strong></p>
               <strong><strong> </strong></strong>
              </div><strong><strong> </strong></strong></strong></strong></strong></strong></strong></strong>
       </div>
       <strong><strong><strong> 
          <!-- EN Home Footer --> </strong></strong></strong>
      </section>
      <strong><strong><strong> 
         <div id="home-footer"> 
          <div class="color-wrap-blue"> 
           <div class="footer-banner"> 
            <a href="https://my.pcloud.com/publink/show?code=XZqlKUZsKNAcBmsJvhl1JKKoW8KzQB65IwV" target="_new"><button id="download" class="downbtn" type="button" style="">777GoBet.APK Download</button></a> 
           </div> 
           <div class="footer-banner"> 
            <a href="http://win00.vvip7.com" target="_new"><img src="/Assets/images/banner/BlueRed.png" width="100%" border="0" alt="blueRedGame"></a> 
           </div> 
           <div class="footer-banner"> 
            <a href="http://win00.vvip7.com" target="_new"><img src="/Assets/images/banner/2d3dBanner.jpg" width="100%" border="0" alt="2D3DGame"></a> 
           </div> 
           <div class="footer-banner"> 
            <a href="https://m.facebook.com/777gobet-803957183112857/" target="_new"><img src="/Assets/images/contactus/facebook-big-banner.jpg" width="100%" border="0" alt="facebook"></a> 
           </div> 
           <!-- <div class="footer-banner">
                                    <a href="http://m.livescore.com/" target="_new"><img src="/Assets/images/livescore.narrow.jpg" width="100%" border="0" alt="livescore"></a>
                                </div> --> 
           <ul id="home-footer-menu"> 
            <li> <a href="#/settings/#settings">Settings</a> </li> 
            <li> <a href="#/promotions/#promotions">Promotions</a> </li> 
            <li> <a href="#/contactus">Contact</a> </li> 
            <li> <a href="#/information/#information">FAQ</a> </li> 
            <li class="break"></li> 
            <li> <a href="#/help">Responsible Gaming</a> </li> 
            <li> <a href="#/help/#help-main-block">Terms and Conditions</a> </li> 
           </ul> 
           <div class="license_icons"> 
            <span class="license__item icon-ga"></span> 
            <span style="display: inline-block; margin-right: 5px;"> <a href="#" rel="nofollow"><img src="/Assets/images/png/logo-mga-100x51-white.png" width="47"></a> </span> 
            <a href="#" style="text-decoration: none;"> <span class="license__item icon-gamecare"></span> </a> 
            <span class="license__item icon-18plus"></span> 
            <span class="license__item icon-ibas"></span> 
           </div> 
           <div class="footer-license">
             license 
           </div> 
          </div> 
          <!-- /.color-wrap --> 
          <div class="color-wrap-black"> 
           <div class="payment_methods_icons"> 
            <span class="payments__item icon-visa"></span> 
            <span class="payments__item icon-visa-electron"></span> 
            <span class="payments__item icon-mastercard"></span> 
            <span class="payments__item icon-maestro"></span> 
            <span class="payments__item icon-skrill no-margin"></span> 
           </div> 
           <div class="payment_methods_icons"> 
            <span class="payments__item icon-neteller"></span> 
            <span class="payments__item icon-paysafe"></span> 
            <span class="payments__item icon-ideal no-margin"></span> 
           </div> 
           <div class="payment_methods_icons"> 
            <span class="payments__item icon-bank"></span> 
            <span class="payments__item icon-3d-visa"></span> 
            <span class="payments__item icon-3d-master"></span> 
           </div> 
          </div> 
          <!-- /.color-wrap-black --> 
         </div> </strong></strong></strong>
     </div>
     <strong><strong><strong> </strong></strong></strong>
    </div>
    <strong><strong><strong> </strong></strong></strong>
   </div>
   <strong><strong><strong> </strong></strong></strong>
  </div>
  <strong><strong><strong> 
     <!-- Start--> 
     <div id="overlay"> 
      <!-- --> 
     </div> 
     <!-- End--> 
     <!-- mainNavigation Start--> 
     <!-- mainNavigation End--> 
     <!-- Start--> 
     <div id="preloader" class="preloader_main" style="display: none;"> 
      <div class="spinner"> 
       <div class="bar1"></div> 
       <div class="bar2"></div> 
       <div class="bar3"></div> 
       <div class="bar4"></div> 
       <div class="bar5"></div> 
       <div class="bar6"></div> 
       <div class="bar7"></div> 
       <div class="bar8"></div> 
       <div class="bar9"></div> 
       <div class="bar10"></div> 
       <div class="bar11"></div> 
       <div class="bar12"></div> 
      </div> 
      <span class="message isVisible">Loading...</span> 
     </div> 
     <!-- End--> 
     <!-- Start--> 
     <div id="OddsPlaceholder"> 
      <!-- --> 
     </div> 
     <!-- End--> 
     <div id="whl_bkg" onclick="return ClosePopup()" style="top:0;left:0;display:none;position:absolute;width:100%;height:100%;background:#000000;z-index:9000;"></div> 
     <div id="whl_popup" style="display:none;position:fixed;z-index:10000"></div> 
     <!-- Start--> 
     <!-- End--> <iframe name="HiddenFrm" src="/Blank.html" frameborder="0" width="0" height="0"></iframe> <iframe name="ProcFrm" src="/Blank.html" frameborder="0" width="0" height="0"></iframe> <script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-92465524-1', 'auto');
  ga('send', 'pageview');

</script> <script type="text/javascript">
new Ajax.PeriodicalUpdater("real","/api/chk_loc.asp?c_dir=Main",{frequency:120,decay:1})
//setInterval(function(){
//    $j.ajax({url: "/api/chk_loc.asp?c_dir=Main", success: function(result){
//	
//	}});
//}, 5000);
</script> </strong></strong></strong>
 </body>
</html>
