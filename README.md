# ASP.NET Practical Lab — Created by Mani

Based on the original 39-page ASP.NET practical PDF. The nine available experiments retain the original lab controls, examples and logic, with four-space indentation and minimal execution-related adjustments.

| Program | ASPX | C# |
| --- | --- | --- |
| 01 — Web Applications | [Default.aspx](ASP.NET-Practicals/01-Web-Applications/Default.aspx) | [Default.aspx.cs](ASP.NET-Practicals/01-Web-Applications/Default.aspx.cs) |
| 02 — HTML Controls | [Default.aspx](ASP.NET-Practicals/02-HTML-Controls/Default.aspx) | [Default.aspx.cs](ASP.NET-Practicals/02-HTML-Controls/Default.aspx.cs) |
| 03 — Server Controls | [Default.aspx](ASP.NET-Practicals/03-Server-Controls/Default.aspx) | [Default.aspx.cs](ASP.NET-Practicals/03-Server-Controls/Default.aspx.cs) |
| 04 — Web Controls | [Default.aspx](ASP.NET-Practicals/04-Web-Controls/Default.aspx) | [Default.aspx.cs](ASP.NET-Practicals/04-Web-Controls/Default.aspx.cs) |
| 05 — List Controls | [Default.aspx](ASP.NET-Practicals/05-List-Controls/Default.aspx) | [Default.aspx.cs](ASP.NET-Practicals/05-List-Controls/Default.aspx.cs) |
| 06 — Rich Validation Controls | [Default.aspx](ASP.NET-Practicals/06-Rich-Validation-Controls/Default.aspx) | [Default.aspx.cs](ASP.NET-Practicals/06-Rich-Validation-Controls/Default.aspx.cs) |
| 07 — Data Controls | [Default.aspx](ASP.NET-Practicals/07-Data-Controls/Default.aspx) | [Default.aspx.cs](ASP.NET-Practicals/07-Data-Controls/Default.aspx.cs) |
| 11 — XML Classes | [Default.aspx](ASP.NET-Practicals/11-XML-Classes/Default.aspx) | [Default.aspx.cs](ASP.NET-Practicals/11-XML-Classes/Default.aspx.cs) |
| 12 — Online Examination | [Default.aspx](ASP.NET-Practicals/12-Online-Examination/Default.aspx) | [Default.aspx.cs](ASP.NET-Practicals/12-Online-Examination/Default.aspx.cs) |

Programs 8, 9 and 10 are not included in the source PDF.

## Run in Visual Studio 2019 on Windows

1. Install the ASP.NET and web development workload and .NET Framework 4.8 developer pack.
2. Clone or download the repository and extract it.
3. Open Visual Studio → File → Open → Web Site → select the ASP.NET-Practicals folder as a file-system website.
4. Right-click index.html → Set as Start Page, then Ctrl+F5 to launch with IIS Express. Alternatively, right-click a Default.aspx file and choose View in Browser.
5. Select an experiment. Do not open ASPX directly from File Explorer or expect it to run on GitHub.

## Compatibility adjustments

- CodeFile directives support the Website model without generated designer files; programs 1–3 use distinct namespaces to prevent duplicate class names.
- Web.config targets .NET Framework 4.8 and enables traditional Web Forms validation without a jQuery dependency.
- Equivalent older C# syntax supports the default dynamic compiler.
- Program 5 independent buttons do not trigger country validation.
- Program 11 saves students.xml under App_Data (requires write permission); the XML records are ignored by Git.
- Program 12 corrects the misspelled distractor "Cental".
- A simple index provides navigation only; no new practicals or UI themes are added.

These are educational examples, not production-hardened applications. Windows/IIS runtime execution has not been verified here.
