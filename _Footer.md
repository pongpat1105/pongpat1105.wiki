
<!DOCTYPE HTML>
<html lang="th"><!-- InstanceBegin template="/Templates/member.dwt" codeOutsideHTMLIsLocked="false" -->
<head>
<meta charset="UTF-8" />
<link rel="shortcut icon" href="../favicon.ico" />
<link href='https://fonts.googleapis.com/css?family=Kanit&subset=thai,latin' rel='stylesheet' type='text/css'>
<link href="../css/maincss.css" rel="stylesheet" type="text/css" />
<link href="../css/menusidebar.css" rel="stylesheet" type="text/css" />
<link href="../css/admin.css" rel="stylesheet" type="text/css" />
<link href="../css/content.css" rel="stylesheet" type="text/css" />
<link href="../css/firstpage.css" rel="stylesheet" type="text/css" />
<link href="../css/index.css" rel="stylesheet" type="text/css" />
<link href="../css/form-ui.css" rel="stylesheet" type="text/css" />
<link href="../css/table-report.css" rel="stylesheet" type="text/css" />
<link href="../css/count-page.css" rel="stylesheet" type="text/css" />
<link href="../css/down.css" rel="stylesheet" type="text/css" />
<script src="../SpryAssets/SpryAccordion.js" type="text/javascript"></script>
<link href="../SpryAssets/SpryAccordion.css" rel="stylesheet" type="text/css" />
<script src="../js/close-window.js" type="text/javascript"></script>
<script src="../js/popup.js" type="text/javascript"></script>
<script src="../SpryAssets/SpryTabbedPanels.js" type="text/javascript"></script>
<link href="../SpryAssets/SpryTabbedPanels.css" rel="stylesheet" type="text/css" />
<script src="../SpryAssets/SpryTooltip.js" type="text/javascript"></script>
<link href="../SpryAssets/SpryTooltip.css" rel="stylesheet" type="text/css" />
<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.9.1/jquery.min.js"></script>
<script type="text/javascript" src="../fancybox/lib/jquery.mousewheel-3.0.6.pack.js"></script>

<!-- Add fancyBox -->
<link rel="stylesheet" href="../fancybox/source/jquery.fancybox.css?v=2.1.5" type="text/css" media="screen" />
<script type="text/javascript" src="../fancybox/source/jquery.fancybox.pack.js?v=2.1.5"></script>

<!-- Optionally add helpers - button, thumbnail and/or media -->
<link rel="stylesheet" href="../fancybox/source/helpers/jquery.fancybox-buttons.css?v=1.0.5" type="text/css" media="screen" />
<script type="text/javascript" src="../fancybox/source/helpers/jquery.fancybox-buttons.js?v=1.0.5"></script>
<script type="text/javascript" src="../fancybox/source/helpers/jquery.fancybox-media.js?v=1.0.6"></script>

<link rel="stylesheet" href="../fancybox/source/helpers/jquery.fancybox-thumbs.css?v=1.0.7" type="text/css" media="screen" />
<script type="text/javascript" src="../fancybox/source/helpers/jquery.fancybox-thumbs.js?v=1.0.7"></script>

	

	<!-- Add mousewheel plugin (this is optional) -->
	<script type="text/javascript" src="../fancyapps/lib/jquery-1.10.1.min.js"></script>
	<script type="text/javascript" src="../fancyapps/lib/jquery.mousewheel-3.0.6.pack.js"></script>

	<!-- Add fancyBox main JS and CSS files -->
	<script type="text/javascript" src="../fancyapps/source/jquery.fancybox.js?v=2.1.5"></script>
	<link rel="stylesheet" type="text/css" href="../fancyapps/source/jquery.fancybox.css?v=2.1.5" media="screen" />

	<!-- Add Button helper (this is optional) -->
	<link rel="stylesheet" type="text/css" href="../fancyapps/source/helpers/jquery.fancybox-buttons.css?v=1.0.5" />
	<script type="text/javascript" src="../fancyapps/source/helpers/jquery.fancybox-buttons.js?v=1.0.5"></script>

	<!-- Add Thumbnail helper (this is optional) -->
	<link rel="stylesheet" type="text/css" href="../fancyapps/source/helpers/jquery.fancybox-thumbs.css?v=1.0.7" />
	<script type="text/javascript" src="../fancyapps/source/helpers/jquery.fancybox-thumbs.js?v=1.0.7"></script>

	<!-- Add Media helper (this is optional) -->
	<script type="text/javascript" src="../fancyapps/source/helpers/jquery.fancybox-media.js?v=1.0.6"></script>

	<script type="text/javascript">
		$(document).ready(function() {
			/*
			 *  Simple image gallery. Uses default settings
			 */

			$('.fancybox').fancybox();

			/*
			 *  Different effects
			 */

			// Change title type, overlay closing speed
			$(".fancybox-effects-a").fancybox({
				helpers: {
					title : {
						type : 'outside'
					},
					overlay : {
						speedOut : 0
					}
				}
			});

			// Disable opening and closing animations, change title type
			$(".fancybox-effects-b").fancybox({
				openEffect  : 'none',
				closeEffect	: 'none',

				helpers : {
					title : {
						type : 'over'
					}
				}
			});

			// Set custom style, close if clicked, change title type and overlay color
			$(".fancybox-effects-c").fancybox({
				wrapCSS    : 'fancybox-custom',
				closeClick : true,

				openEffect : 'none',

				helpers : {
					title : {
						type : 'inside'
					},
					overlay : {
						css : {
							'background' : 'rgba(238,238,238,0.85)'
						}
					}
				}
			});

			// Remove padding, set opening and closing animations, close if clicked and disable overlay
			$(".fancybox-effects-d").fancybox({
				padding: 0,

				openEffect : 'elastic',
				openSpeed  : 150,

				closeEffect : 'elastic',
				closeSpeed  : 150,

				closeClick : true,

				helpers : {
					overlay : null
				}
			});

			/*
			 *  Button helper. Disable animations, hide close button, change title type and content
			 */

			$('.fancybox-buttons').fancybox({
				openEffect  : 'none',
				closeEffect : 'none',

				prevEffect : 'none',
				nextEffect : 'none',

				closeBtn  : false,

				helpers : {
					title : {
						type : 'inside'
					},
					buttons	: {}
				},

				afterLoad : function() {
					this.title = 'Image ' + (this.index + 1) + ' of ' + this.group.length + (this.title ? ' - ' + this.title : '');
				}
			});


			/*
			 *  Thumbnail helper. Disable animations, hide close button, arrows and slide to next gallery item if clicked
			 */

			$('.fancybox-thumbs').fancybox({
				prevEffect : 'none',
				nextEffect : 'none',

				closeBtn  : false,
				arrows    : false,
				nextClick : true,

				helpers : {
					thumbs : {
						width  : 50,
						height : 50
					}
				}
			});

			/*
			 *  Media helper. Group items, disable animations, hide arrows, enable media and button helpers.
			*/
			$('.fancybox-media')
				.attr('rel', 'media-gallery')
				.fancybox({
					openEffect : 'none',
					closeEffect : 'none',
					prevEffect : 'none',
					nextEffect : 'none',

					arrows : false,
					helpers : {
						media : {},
						buttons : {}
					}
				});

			/*
			 *  Open manually
			 */

			$("#fancybox-manual-a").click(function() {
				$.fancybox.open('1_b.jpg');
			});

			$("#fancybox-manual-b").click(function() {
				$.fancybox.open({
					href : 'iframe.html',
					type : 'iframe',
					padding : 5
				});
			});

			$("#fancybox-manual-c").click(function() {
				$.fancybox.open([
					{
						href : '1_b.jpg',
						title : 'My title'
					}, {
						href : '2_b.jpg',
						title : '2nd title'
					}, {
						href : '3_b.jpg'
					}
				], {
					helpers : {
						thumbs : {
							width: 75,
							height: 50
						}
					}
				});
			});


		});
	</script>﻿<meta name="MSSmartTagsPreventParsing" content="TRUE">
<meta name="title" content="WELCOME TO EASYTASKS ! เว็ปโพสโฆษณาใหม่มาแรงแห่งปี ง่ายนิดเดียว แค่โพสๆ แชร์ๆ ก็ได้เงิน">
<meta name="keywords" content="Easytask investment, ลงทุนออนไลน์, เว็ปโพสโฆษณา, หาเงินออนไลน์">
<meta name="description" content="easytasks ระบบใหม่ที่เปลี่ยนการเล่น social network ให้กลับมาเป็นเงิน สร้างรายได้ง่ายๆ ในสังคมออนไลน์ ควบคู่ไปกับระบบการช่วยเหลือกันระหว่างเพื่อนสมาชิก เล่นง่าย จ่ายจริง รวดเร็วทันใจ ง่ายๆแค่ คลิก แชร์ โพสต์ หรือบอกต่อเรื่องราวดีๆกับเพื่อนของคุณ  ปรากฏการณ์แรกในเมืองไทย สุดยอดเวปโฆษณาไทย ที่ช่วยสร้างรายได้ให้คุณมากกว่า 30,000 + บาทต่อเดือน !!">
<meta property="og:image" content="http://easytasks.net/images-upload/1464336061.jpg" />
<meta name="rating" content="General">
<meta name="ms.locale" content="en-th">
<meta name="robots" content="index, follow">
<meta name="googlebot" content="index, follow">
<meta name="revisit-after" content="7 days">
<!-- InstanceBeginEditable name="doctitle" -->
<title>หน้าหลักสมาชิก</title>
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-74759125-1', 'auto');
  ga('send', 'pageview');

</script><!-- InstanceEndEditable -->
<!-- InstanceBeginEditable name="head" -->
<!-- InstanceEndEditable -->
<script type="text/javascript">
	$(document).ready(function() {
		$("#fancybox").fancybox();
	});
</script></head>

<body  >
<header>
    	<div class="header-wrapper" id="go-to-top">
            <div class="nav-menu-wrap">
                            <div class="header-logo-wrapper">
                <a href=""><img src="../images-upload/1463749767.jpg" title="sky worlds" height="80" border="0"></a>
                </div><!--header-logo-wrap-->
                <div class="header-right-wrap"> 
                           <ul class="navi-header">
                                <li><a href="../index.php">หน้าแรก</a></li><li><a href="../content/About-us.html">เกี่ยวกับเรา</a></li><li><a href="../packages">แผนการจ่าย</a></li><li><a href="../content/วิธีการใช้งาน.html">วิธีการใช้งาน</a></li><li><a href="../content/แนะนำการทำงาน.html">แนะนำการทำงาน</a></li>                                <li><a href="../member/">บัญชีของคุณ</a></li>
                                <li><a href="../member/logout.php">ออกจากระบบ</a></li>
                                                      
                            </ul><!--navi-->
                
                </div><!--header-right-wrap-->
            </div><!--nav-menu-wrap-->
</div><!--header-wrapper-->
</header>
<script type="text/javascript">
$(document).ready(function() {
var stickySideTop = $('.nav-menu-wrap').offset().top;

var stickySide = function(){
var scrollTop = $(window).scrollTop();
     
if (scrollTop > stickySideTop) { 
    $('.nav-menu-wrap').addClass('sticky');
} else {
    $('.nav-menu-wrap').removeClass('sticky'); 
}
};

stickySide();

$(window).scroll(function() {
	stickySide();
});
});
</script></header>
<div id="wrapper">
    <section>
        	
        	<article>
            	<div class="content-wrap"> 
                	<div class="member-sidebar-wrap">
                    	<div class="member-profile-top-wrap">
	<div class="member-profile-icon"><a href="personal.php" >
    <img src="../images-upload/1465618182.jpg" />    </a></div><!--member-profile-icon-->
    <div class="member-profile-username">pongpat1105</div><!--member-profile-username-->
    <!--member-profile-username-->
</div><!--member-header-top-wrap-->
<div class="member-profile-balance-text">ยอดเงิน</div><!--member-profile-balance-text-->
<div class="member-profile-balance-num">0.00 <span>THB</span></div><!--member-profile-balance-num-->
<ul class="sidebar-portfolio-cat-name">
<li><a href="../member/index.php" ><span><img src="../images-upload/1463753249.jpg" height="30" style="margin-top:-3px;" /></span>หน้าหลัก</a></li><li><a href="../member/ads-report.php" ><span><img src="../images-upload/1463753428.jpg" height="30" style="margin-top:-3px;" /></span>คลังโฆษณา</a></li><li><a href="../member/packages.php" ><span><img src="../images-upload/1463753607.jpg" height="30" style="margin-top:-3px;" /></span>แพ็คเกจ</a></li><li><a href="../member/donation.php" ><span><img src="../images-upload/1463752076.jpg" height="30" style="margin-top:-3px;" /></span>การบริจาค</a></li><li><a href="../member/home-work.php" ><span><img src="../images-upload/1463754610.jpg" height="30" style="margin-top:-3px;" /></span>ส่งการบ้าน</a></li><li><a href="../member/withdraw.php" ><span><img src="../images-upload/1463753470.jpg" height="30" style="margin-top:-3px;" /></span>ถอนเงิน</a></li><li><a href="../member/transfer-alert.php" ><span><img src="../images-upload/1463753706.jpg" height="30" style="margin-top:-3px;" /></span>ประวัติแจ้งโอนเงิน</a></li><li><a href="../member/transfer-approved.php" ><span><img src="../images-upload/1463753738.jpg" height="30" style="margin-top:-3px;" /></span>รออนุมัติการโอน</a></li><li><a href="../member/balance-report.php" ><span><img src="../images-upload/1463753456.jpg" height="30" style="margin-top:-3px;" /></span>รายงานการเงิน</a></li><li><a href="../member/referrals.php" ><span><img src="../images-upload/1463753774.jpg" height="30" style="margin-top:-3px;" /></span>สายงาน</a></li></ul>                    </div><!--member-sidebar-wrap-->
                    <div class="member-content-wrap">
        		<!-- InstanceBeginEditable name="EditRegion4" -->
<div class="contact-header-subject">หน้าหลักสมาชิก</div><!--contact-header-subject-->
<br><div style="margin-top:20px;"><img src="../images-upload/1465615647.jpg" width="100%" /></div><div class="member-referral-link"><span>ลิ้งค์แนะนำ : </span>http://easytasks.net/?ref=pongpat1105</div><!--member-referral-link-->
			<!-- InstanceEndEditable -->   
                	</div><!--member-content-wrap--> 
                </div><!--content-wrap-->
        	</article>   
    </section>
    <div id="clearboth"></div><!--clearboth-->
    
</div><!--wrapper-->

<footer>
    	<footer>
    <div class="footer-wrap">
    	<div class="header-top-block">

	<div class="footer-inline-left">
        <div class="footer-inline-1">
        	<div class="footer-inline-1-top">
        	<img src="../images-upload/1463749767.jpg" width="50%" title="Skyworlds" alt="Skyworlds" border="0">
            </div><!--footer-inline-1-top-->
            <div class="footer-inline-1-bottom"></div><!--footer-inline-1-bottom-->
        </div><!--footer-inline-1-->
        <div class="footer-inline-2">
        <div class="footer-text-header">Main menu</div><!--footer-text-header-->
					<div class="footer-text-menu"><a href="../index.php">หน้าแรก</a></div>
<div class="footer-text-menu"><a href="../content/About-us.html">เกี่ยวกับเรา</a></div>
<div class="footer-text-menu"><a href="../packages">แผนการจ่าย</a></div>
<div class="footer-text-menu"><a href="../content/วิธีการใช้งาน.html">วิธีการใช้งาน</a></div>
<div class="footer-text-menu"><a href="../content/แนะนำการทำงาน.html">แนะนำการทำงาน</a></div>
        </div><!--footer-inline-2-->
    </div><!--footer-inline-left-->
    <div class="footer-inline-right">
    	<div class="footer-inline-3">
            <div class="footer-text-header">Easytasks</div><!--footer-text-header-->
            <div class="footer-text-menu"><a href="../member/register.php">สมัครสมาชิก</a></div><!--footer-text-menu-->
            <div class="footer-text-menu"><a href="../member/login.php">เข้าสู่ระบบ</a></div><!--footer-text-menu-->
        </div><!--footer-inline-3-->
        <div class="footer-inline-4">
        	<div id="fb-root"></div>
				<script>(function(d, s, id) {
                  var js, fjs = d.getElementsByTagName(s)[0];
                  if (d.getElementById(id)) return;
                  js = d.createElement(s); js.id = id;
                  js.src = "//connect.facebook.net/th_TH/sdk.js#xfbml=1&version=v2.0";
                  fjs.parentNode.insertBefore(js, fjs);
                }(document, 'script', 'facebook-jssdk'));</script>
                <div class="fb-like-box" data-href="https://www.facebook.com/Easytasks-Make-Money-1675839305988146" data-width="250" data-height="200" data-colorscheme="dark" data-show-faces="true" data-header="false" data-stream="false" data-show-border="false"></div>
        </div><!--footer-inline-4-->
    </div><!--footer-inline-right-->
    

<div class="footer-copy-right">© 2016 Easytasks.net All Right Reserve.</div>
</div><!--header-top-block-->
    </div><!--footer-wrap-->
</footer></footer>
</body>
<!-- InstanceEnd --></html>