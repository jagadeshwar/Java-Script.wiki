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