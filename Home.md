function addRow(){
	 var table = document.getElementById("optionTable");
 
      var rowCount = table.rows.length;
      var row = table.rows[rowCount-1];
      var textField = row.cells[1].childNodes[0];
      var textValue = $(row.cells[1]).find('input').val();
     
      if($.trim(textValue) == ''){
      	 $(textField).next().remove('.errorPopup');
      	 $(textField).after("<div class='errorPopup'>Please Provide Option</div>");	
      	 $(textField).focus();
      	return;	
      }
      var row = table.insertRow(rowCount);
	  row.id = rowCount;
      var cell2 = row.insertCell(0);
      cell2.innerHTML = rowCount + 1;

      var cell3 = row.insertCell(1);
      var element2 = document.createElement("input");
      element2.type = "text";
      element2.name = "option";
      element2.onblur = function(){
      	 $(this).next().remove('.errorPopup');
      };
      cell3.appendChild(element2);
      
      var cell4 = row.insertCell(2);
      var element3 = document.createElement("img");
      element3.src = "images/delete_icon.png";
      element3.id = rowCount;
      element3.onclick = function(){
      	 deleteRow( $(this).closest('td'));
      };
       cell4.appendChild(element3);
}



**For Dynamic input radio buttons and to get values**

if($.trim($("#feeback").val()) != ""){
		jQuery('input[type=radio]').each(function () {
			if(this.checked == true){
				var optionId = $(this).attr("id");
				var value = $(this).val();
				var object = $(this).parent().find('[type=hidden]');
				var subObject = "";
				jQuery( $(this).parent().find('[type=hidden]')).each(function (i) {
					if(i == 0){
						object = $(this);
					}else{
						subObject = $(this);
					}
				})
				
				var hiddenOptionId = object;
				$(hiddenOptionId).val(optionId);
				var hiddenOptionvalue = subObject;
				$(hiddenOptionvalue).val(value);
			}
		});






var formData = new FormData();
		formData.append("wirelessNumber", $('#ajaxCurrMTN').val());
		formData.append("primaryPlanId", $('#primaryChoosePlanId').val()); 
		formData.append("dfPlanId", $('#dfChoosePlanId').val());
		formData.append("tfPlanId", $('#tfChoosePlanId').val());
		formData.append("voiceOrData", "voice");
		formData.append("notes", $('#notes').val());
		
		$.ajax({
			url : 'analytics_saveUpdates.action',
			cache : false,
			data : formData,
			type : 'POST',
			contentType : false,
			processData : false,
			dataType: 'text',
			success : function(Data) {
				if(Data == 'success'){
					$("#successMess").html("Rate plan proposals saved successfully");
					$("#successMess").show();
					setTimeout("$('#successMess').fadeOut('slow');",2000);
				}else{
					$("#errorMess").html("Unable to save the Rate plan proposals");
					$("#errorMess").show();
					setTimeout("$('#errorMess').fadeOut('slow');",2000);
				}
				$("#processdiv").hide();
			}
		});




function showTicketDetails(ticketId,ticketCode,helpdeskCompanyId,url){
	var formObj = document.createElement("form");
	formObj.setAttribute("method", "post");
	formObj.setAttribute("action", url);
	var input = document.createElement("input");
    input.type = "hidden";
    input.name = "ticketId";
    input.value = ticketId;
    formObj.appendChild(input);
    var input2 = document.createElement("input");
    input2.type = "hidden";
    input2.name = "companyId";
    input2.value = helpdeskCompanyId;
    formObj.appendChild(input2);
    var input3 = document.createElement("input");
    input3.type = "hidden";
    input3.name = "ticketCode";
    input3.value = ticketCode;
    formObj.appendChild(input3);
    document.body.appendChild(formObj);
    formObj.submit();
}