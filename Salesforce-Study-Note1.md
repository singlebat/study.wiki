<apex:page controller="YojituController"  docType="html-5.0"  showHeader="true" sidebar="true"  id="Page">
    <head>
        <apex:stylesheet value="{!$Resource.jquery_mmenu_css}"/>
        <apex:stylesheet value="{!$Resource.animate_css}"/>
        <apex:styleSheet value="{!$Resource.status_slider_popup_css}"/>      
        <!-- Import the Design System style sheet -->
<!-- 使用这个可以导入slds-->
      	<apex:slds />
<!-- 使用链接的方式导入JQuery-->
        <script src="https://code.jquery.com/jquery-1.11.1.js"></script>         
        <script src="{!URLFOR($Resource.jquery_mmenu_min_js)}"></script>
        <script src="{!URLFOR($Resource.knob_js)}"></script>
        <script src="{!URLFOR($Resource.jquery_layout_js)}"></script>
<!--调用JQuery的插件。只需引用即可。更多功能，可以去https://www.jqueryscript.net/上查找-->
        <script src="{!URLFOR($Resource.FixTableHeader)}"></script>
	    <style type="text/css">
	        #vf-page .linkBtn { 
	            -webkit-border-radius: 5px; 
	            -moz-border-radius: 5px; 
	            border-radius: 5px;
	            border: solid 1px #2A94D6;
	            padding: 5px 20px;
	            font-weight: bold;
	            color: white !important;
	            background-color: black;
	            text-decoration: none;
	            margin-left: 10px;
	            display: inline-block;
           	    background:#5ab4bd;
	        }
	        #vf-page .linkBtn:hover {
	            opacity: 0.7;
	        }
            html {
                height: 100%
            }
            
            body {
                font-family: "ProximaNovaSoft-Regular", "ITCOfficinaSerifBookRegular", "Calibri", "Helvetica", "Arial", "sans-serif";
                height: 100%;
            }
    
            a, a:hover, a:visited, a:active {
                color: inherit!important;
                text-decoration: none!important;
            }
            
           .myClass{
			color:white !important;
			background:#00CC00 !important;
			}
           
            .header {
                background-color: #1797c0; 
                width: 100%; 
                height: 50px; 
                min-height: 50px;
                overflow: none!important;
            }
            
            .header #title {
                text-align: center; 
                color: white;
                font-size: 15px;        
            }
			.hide{
				display:none;
			}
			.dateFormat{
				visibility:hidden;
			}
        </style>
        <script type='text/javascript'>
            $(document).ready(function() {
                var prentWidth = $(window).width();
                $("#tabDivId").css('max-width', (prentWidth - 70) + 'px').height($(window).height()/7*5);
                $("#fixTable").tableHeadFixer(); 
            });
//动态调整查询结果table的大小，按照取得的屏幕长宽进行自适应
            function doSize(){
             	var prentWidth = $(window).width();
                $("#tabDivId").css('max-width', (prentWidth - 70) + 'px').height($(window).height()/7*5);
//调用插件固定table的表头，需要注意的有两点
//1、table必须在div中
//2.table的id要对的上，此处用的是fixTable
                $("#fixTable").tableHeadFixer(); 
            }
            function docheck(){
            	// 物件             
              	var bukenn = document.getElementById('Page:frmId:bukenn').value;
            	// 対象年月(From)             
              	var FromDate = document.getElementById('Page:frmId:dateFrom').value;
              	// 対象年月(To)              
             	var ToDate = document.getElementById('Page:frmId:dateTo').value;        
             	if(bukenn==null || bukenn==''){
                  alert('物件を指定してください。 ');
                  return;
              	}       
             	if(FromDate==null || FromDate==''){
                  alert('対象年月(From) を指定してください。 ');
                  return;
              	}
              	if(ToDate==null || ToDate==''){
                  alert('対象年月(To) を指定してください。 ');
                  return;
              	}
	            // 対象年月(From)と対象年月(To)の不正の判定
	            if(FromDate.value!=null && ToDate.value!=null && FromDate.value > ToDate.value ){
	                  alert('対象年月(From)と対象年月(To)が大小不正です。 ');
	                  return;
	            }
	            doSearch();
            }
		</script>
   	</head>
	<body id="vf-body">
      <apex:form id="frmId">
     	<div id="vf-page">
	    	<apex:outputPanel id="pageContent" style="height: 100%; width: 100%">
		        <div>
		        	<table class="slds-table slds-table_cell-buffer slds-table_bordered">
			        	<tr class="slds-hint-parent">
			        	    <td style="text-align:right;font-size: 14px;width:40px;font-weight: bold">対象:</td>
			        	    <td style="text-align:left;width:80px;"> 
			        	    	<apex:selectList value="{!taisyous}" multiselect="false" size="1"  style="margin-left: 0px; width:80px;height:22px;">
			            			 	<apex:selectOptions Value="{!kinds}"/>
			        			</apex:selectList>
			        		</td>
			        		 <td style="text-align:right;width:40px;font-size: 14px;font-weight: bold">対象物件:</td>
			        	     <td style="text-align:left;width:150px;">
			        	     	<apex:inputField id="bukenn" value="{!cusOpportunity.PropatyDisplay__c}"  style="margin-left: 0px; width:80%;height:22px;"/>
			        	     </td>
			        	     <td style="text-align:right;width:80px;font-size: 14px;font-weight: bold">対象年月:</td>
			        	     <td style="text-align:left;width:240px;font-size: 14px">
                                   	<div style="margin-top:0px;">
                                		<apex:inputField id="dateFrom" label="From"  value="{!cusOpportunity.Sdate__c}"  
		        	     				  styleClass="" style=" width:120px;height:22px;" showdatePicker="true" /> 
                                   	</div>
                                   	<div style="margin-left:150px;margin-top:-20px;">
                                   		～
                                   	</div>
				        	     	<div style="margin-left:90px;margin-top:-20px;">
	                                    <div>                                         
	                                        <apex:inputField id="dateTo" label="To" value="{!cusOpportunity.Edate__c}" 
	                                                styleClass="" style=" margin-left: 100px;width:120px;height:22px;" showdatePicker="true"/>
	                                    </div>
				        	     	</div>
			        	     </td>
                            <td>
								<apex:commandButton id="cmd" styleClass="slds-button slds-button_inverse" onClick="docheck();return false;" value="検索" 
      							style="font-weight: bold;background:#1797C0;font-color:#ffffff; color: white !important;"/>
                            </td>
			        	</tr>
		        	</table>
		        </div>
	        </apex:outputPanel>
	        <apex:outputPanel rendered="{!if(or(errorMsg=null,errorMsg=''),false,true)}" layout="none"> 
	        	<div style="margin-top:10px;margin-left:30px;color:red;font-size:15px;">
	        		{!errorMsg}
	        	</div>
	        </apex:outputPanel>
	        

            <div style="margin-top:20px;"/>
            <apex:outputPanel rendered="{!if(TruePage==null,false,true)}" layout="none" id="detailpanel"> 
                <!--<div class="slds-table--header-fixed_container" style="height:600px;">-->
                    <div  id="tabDivId" style="overflow: auto;">
                        <table  class="slds-table  slds-table_bordered slds-table--header-fixed" id="fixTable">
                            <thead >
                                <tr  class="slds-text-title_caps" style="height:40px;background-color: #16325c !important;">
                                    <td scope="col" rowspan="2" style="width:200px;border-right: solid 0.78px #cccccc;text-align:center;vertical-align:middle">
                                        <div class="" style="width:100%;height:100%;font-size:20px;color: white;text-align:center;vertical-align:middle">項目</div>
                                    </td>
                                    <td  scope="col" rowspan="2" style="width:80px;border-right: solid 0.78px #cccccc;text-align:center;vertical-align:middle">
                                        <div class="" style="font-size:20px;height:100%;color: white;text-align:center;vertical-align:middle">周期年</div>
                                    </td>
                                    <apex:outputText value="{!tableYear}" escape="false"/>
                                </tr>
                                <tr class="slds-text-title_caps " style="height:40px;background-color: #16325c !important;">
                                    <apex:outputText value="{!tableMonth}" escape="false"/>
                                </tr>
                            </thead>
                            
                            <tbody>
                                <apex:repeat value="{!TruePage}" var="item">
                                    <tr class="slds-hint-parent">
                                        <apex:outputText value="{!item.Koujikoumoku}" escape="false"/>
                                        <apex:outputText value="{!item.syuuki}" escape="false"/>
                                        <apex:repeat value="{!item.moneyList}" var="money">
                                            <apex:outputText value="{!money}" escape="false"/>
                                        </apex:repeat>
                                    </tr>
                                </apex:repeat>
                            </tbody>     
                        </table>
                    </div>
                <!--</div>-->
            </apex:outputPanel>
	         <!--<div style="margin-left:20px;margin-bottom:50px;" class="{!if(TruePage=null,'hide','')}">
		            <apex:commandLink id="commandLink1" action="{!firstB}" rendered="true" value="最初へ" styleClass="linkBtn"/>
					<apex:commandLink id="commandLink2" action="{!previousB}" rendered="true" value="前へ" styleClass="linkBtn"/>
					<apex:commandLink id="commandLink3" action="{!nextB}" rendered="{!HasNextFlag}" value="次へ" styleClass="linkBtn"/>
					<apex:commandLink id="commandLink4" action="{!lastB}" rendered="{!HasNextFlag}" value="最後へ" styleClass="linkBtn"/>
			 </div>-->
	        </div>
<!--oncomplete在function执行完action后执行-->
	    <apex:actionFunction name="doSearch" action="{!doSearch}" rerender="frmId" oncomplete="doSize();"></apex:actionFunction>
        </apex:form>
    </body>
</apex:page>