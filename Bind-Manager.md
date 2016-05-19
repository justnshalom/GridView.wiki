# # # # # # Bind Manager

You can initialize Function Use 
$('#div').bindmanager();
Default Function For bind manager are

$.fn.bindmanager.defaults = {
    tableclass: 'table-hover table-striped',
    headclass: 'thead',
    bodyclass: 'tbody',
    rowsclass: 'tr',
    headrowsclass: 'tr',
    colmclass: 'td',
    thead: 'thead',
    tbody: 'tbody',
    tr: 'tr',
    th: 'th',
    td: 'td',
    list: 'Rows',
    labelarray: {/*
        UserName: "User Name",
        Name: 'Name',
        IsActive: 'Status',
        Edit: {
            label: "Edit",
            id: "UserId",
            name: "UserId"
        },
        Delete: {
            label: "Delete",
            id: "UserId",
            name: "UserId"
        },
        View: {
            label: "View",
            id: "UserId",
            name: "UserId"
        },*/
    },
    searcharray: {
        /*eg:
        UserName:{
        type:text/type:select,
        id:"YourId",
        classname:"YourClass",
        label:"Label For Input"
        ,,,,any attributes to searchbox will appear in it
        }*/
    },
    custombuttonlabel: 'Select',
    custombuttonclass: 'custom',
    custombuttoniconclass: 'glyphicon glyphicon-eye-open',

    bindsearchformclass: ".filterBlock",
    addflag: '0',
    editclass: 'edit1',
    editiconclass: 'fa fa-pencil-square-o',
    viewlabel: 'View',
    viewclass: 'edit1 view1',
    viewiconclass: 'glyphicon glyphicon-eye-open',
    editlabel: 'Edit',
    editflag: '1',
    deleteclass: 'deleteme',
    deleteiconclass: 'delete glyphicon glyphicon-remove',
    outerimageclass:'tourThumb',
    imageclass:"",
    deletelabel: '',
    paginationperpage: 10,
    console: true,
    serverdepend: '',
    bindfresh: false,
    noresultmessage: "There are No Results Found",
    callback:""
};