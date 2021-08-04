TrueTypeFont fonts are used to write content in languages having multi-byte characters like Hindi. Content needs to be processed while being written to PDF with typographic rules like ghyph substitution according to TrueTypeFonts. OpenPDF can leverage [Apache FOP](https://xmlgraphics.apache.org/fop/1.1/releaseNotes_1.1.html#Changes-to-the-Font-Subsystem) for processing typographic rules.
Refer #584


#### Enabling typographic rule processing
Add below dependencies along with OpenPDF for enabling typographic rule processing:
```xml
           <dependency>
               <groupId>org.apache.xmlgraphics</groupId>
               <artifactId>fop</artifactId>
                <version>2.3</version>
            </dependency>
            <dependency>
                <groupId>org.apache.xmlgraphics</groupId>
                <artifactId>xmlgraphics-commons</artifactId>
                <version>2.3</version>
           </dependency>

```

#### Example:

```java
    import com.lowagie.text.*;
    import com.lowagie.text.pdf.PdfWriter;

    import java.io.FileOutputStream;
    import java.io.IOException;

    public class HelloWorld {

        public static void main(String[] args) {

            // Register TrueTypeFont which supports Hindi
            FontFactory.register("C:\\Windows\\Fonts\\NIRMALA.TTF");
            Document document = new Document();
            try {
                PdfWriter.getInstance(document,
                        new FileOutputStream("D:\\workspace\\TMP\\out\\HelloWorld.pdf"));

                document.open();
                document.add(new Chunk(
                        "नमस्ते",
                        FontFactory.getFont("nirmala ui", "Identity-H",false,10,0,null)));
            } catch (DocumentException de) {
                System.err.println(de.getMessage());
            } catch (IOException ioe) {
                System.err.println(ioe.getMessage());
            }
            document.close();
    
        }
    }
```
