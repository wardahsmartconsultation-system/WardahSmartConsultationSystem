const ROOT_FOLDER_ID = '1uCA7VT14LvFZ69OppUMSjuaSKN6LGoRl';

function doPost(e) {
  try {
    const body = JSON.parse(e.postData.contents || '{}');
    const root = DriveApp.getFolderById(body.rootFolderId || ROOT_FOLDER_ID);
    const pdfFolder = getOrCreate(root, 'Consultation Cards', 'PDF');
    const pngFolder = getOrCreate(root, 'Consultation Cards', 'PNG');
    const customerFolder = getOrCreate(root, 'Customer Reports');
    const id = body.resultId || Utilities.getUuid();
    const customer = String(body.customerName || 'Customer').replace(/[^a-zA-Z0-9_-]+/g, '_');
    const pdf = body.pdfBase64 ? saveBase64(pdfFolder, body.pdfBase64, `Wardah-${customer}-${id}.pdf`, MimeType.PDF) : null;
    const png = body.pngBase64 ? saveBase64(pngFolder, body.pngBase64, `Wardah-${customer}-${id}.png`, MimeType.PNG) : null;
    return json({ok:true,pdfUrl:pdf && pdf.getUrl(),pngUrl:png && png.getUrl(),rootFolderId:root.getId(),customerFolderId:customerFolder.getId()});
  } catch(err) { return json({ok:false,error:String(err)}); }
}
function getOrCreate(root, parentName, childName){ let parent=folderByName(root,parentName)||root.createFolder(parentName); return folderByName(parent,childName)||parent.createFolder(childName); }
function folderByName(parent,name){ const it=parent.getFoldersByName(name); return it.hasNext()?it.next():null; }
function saveBase64(folder,b64,name,mime){ const bytes=Utilities.base64Decode(b64); return folder.createFile(Utilities.newBlob(bytes,mime,name)); }
function json(o){return ContentService.createTextOutput(JSON.stringify(o)).setMimeType(ContentService.MimeType.JSON);}
function setupFolders(){ const root=DriveApp.getFolderById(ROOT_FOLDER_ID); getOrCreate(root,'Consultation Cards','PDF'); getOrCreate(root,'Consultation Cards','PNG'); folderByName(root,'Customer Reports')||root.createFolder('Customer Reports'); folderByName(root,'Backup')||root.createFolder('Backup'); return 'Folders ready'; }
