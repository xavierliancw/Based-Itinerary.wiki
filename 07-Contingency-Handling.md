This criterion was demonstrated during the final project demonstration.  
Here is some example code anyway:  
`    case 3://League`  
        `//Validate league`  
        `input = input.simplified();`  
        `input.replace(" ","");`  
        `input = input.toLower();`  
        `if (input == "national" || input == "american")`  
        `{`  
        `    input[0] = input[0].toUpper();`  
        `    data.modLeague(row,input);`  
        `}`  
        `//If neither national nor american, throw error`  
        `else`  
        `{`  
        `    QMessageBox::warning(this, tr("Editing Error"),`  
        `                         tr("League can only be \"National\" "`  
        `                            "or \"American\"."),`  
        `                         QMessageBox::Ok);`  
        `}`  
        `break;`  