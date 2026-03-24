(function getNotificationHeadingAndMessage(
    /*GlideRecord of record changed to cause notification*/
    target,
    /*GlideRecord of event triggered to cause notification*/
    event,
    /*Recipient Table Name*/
    recipientTable,
    /*Recipient Sys Id*/
    recipientSysId) {
 
 
 
    var messageHeading = "Approval Required";
    var messageContent = "";
 
 
    /* Get approver (recipient) */
    var recipient = new GlideRecord(recipientTable);
 
    if (recipient.get(recipientSysId)) {
        messageContent += "Dear " + recipient.getDisplayValue('first_name') + ",\n\n";
    }
    gs.info("Change triggered");
 
    /* Get actual record being approved */
    var approvalRecord = target.sysapproval.getRefRecord();
    var docid;
    if (target.document_id) {
        docid = target.document_id.getRefRecord();
    }
    var tableName = approvalRecord.getTableName();
 
    /* Knowledge Approval */
    if (target.document_id) {
        if (docid.getTableName() == "kb_knowledge" || docid.getTableName().startsWith("kb_")) {
 
 
            messageHeading = "Knowledge Article Approval Required";
 
            messageContent +=
                "**Article Number:** " + docid.number + "\n\n" +
                "**Title:** " + docid.short_description + "\n\n" +
                "**Knowledge Base:** " + docid.kb_knowledge_base.getDisplayValue() + "\n\n" +
                "**Author:** " + docid.author.getDisplayValue() + "\n\n" +
                "**Workflow:** " + docid.workflow_state;
        }
    }
    /* CHANGE REQUEST APPROVAL */
 
    if (tableName == "change_request") {
 
        messageHeading = "Change Approval Required";
 
        messageContent +=
            "**Change Number:** " + approvalRecord.number + "\n\n" +
            "**Short Description:** " + approvalRecord.short_description + "\n\n" +
            "**Risk:** " + approvalRecord.risk.getDisplayValue() + "\n\n" +
            "**Planned Start Date:** " + approvalRecord.start_date + "\n\n" +
            "**Planned end Date:** " + approvalRecord.end_date;
 
    }
    /* RITM APPROVAL */
    else if (tableName == "sc_req_item") {
        gs.info("request coming itm");
 
        messageHeading = "Request Item Approval Required";
 
        messageContent +=
            "**RITM:** " + approvalRecord.number + "\n\n" +
            "**Item:** " + approvalRecord.cat_item.getDisplayValue() + "\n\n" +
            "**Requested For:** " + approvalRecord.requested_for.getDisplayValue();
        var variables = approvalRecord.variables.getElements();
 
        if (variables && variables.length > 0) {
 
            messageContent += "\n\n**Requested Item Details:**\n";
 
            for (var i = 0; i < variables.length; i++) {
 
                var question = variables[i].getQuestion().getLabel();
                var value = variables[i].getDisplayValue();
 
                if (value) {
                    /*  skip empty variables */
                    messageContent += "- **" + question + ":** " + value + "\n";
                }
            }
        }
 
        /* Request Approval */
 
    } else if (tableName == "sc_request") {
        gs.info("Request loaded");
 
        messageHeading = "Request Approval Required";
 
        messageContent +=
            "**Request Number:** " + approvalRecord.number + "\n\n" +
            "**Requested By:** " + approvalRecord.requested_for.getDisplayValue() + "\n\n" +
            "**Price:** " + approvalRecord.price + "\n\n" +
            "**Due Date:** " + approvalRecord.due_date;
 
 
    }
 
    /* Add approval state info */
    messageContent += "\n\n**Approval State:** " + target.state.getDisplayValue();
    gs.info("Done ----");
 
    return {
        messageHeading: messageHeading,
        messageContent: messageContent
    };
 
})(target, event, recipientTable, recipientSysId);
