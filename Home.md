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
