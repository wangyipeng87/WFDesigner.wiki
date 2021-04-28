# 说明
啊啊大的 
  var des;
        $(document).ready(function() {
            des = $("#divdesign").wfdesigner();
            des.initDesign();
            $("#btnaddnode").click(function() {
                des.addNode();
            });
            $("#btnaddrule").click(function() {
                des.addRule();
            });
        });