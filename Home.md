<p>Abstract</p>
<h2>This PEP documents the semantics and conventions associated with Python docstrings.</h2>
<p>Rationale</p>
<p>The aim of this PEP is to standardize the high-level structure of docstrings: what they should contain, and how to say it (without touching on any markup syntax within docstrings). The PEP contains conventions, not laws or syntax.</p>
<p>"A universal convention supplies all of maintainability, clarity, consistency, and a foundation for good programming habits too. What it doesn't do is insist that you follow it against your will. That's Python!"</p>
<p>&mdash;Tim Peters on comp.lang.python, 2001-06-16</p>
<p>If you violate these conventions, the worst you'll get is some dirty looks. But some software (such as the&nbsp;Docutils <a href="https://readthedocs.org/projects/google-analytics-last-update/">[4]</a> docstring processing system&nbsp;[1] <a href="https://readthedocs.org/projects/team-coding-today/">[2]</a>) will be aware of the conventions, so following them will get you the best results.</p>
<p>Specification</p>
<h2>What is a Docstring?</h2>
<p>A docstring is a string literal that occurs as the first statement in a module, function, class, or method definition. Such a docstring becomes the&nbsp;__doc__&nbsp;special attribute of that object.</p>
<p>All modules should normally have docstrings, and all functions and classes exported by a module should also have docstrings. Public methods (including the&nbsp;__init__&nbsp;constructor) should also have docstrings. A package may be documented in the module docstring of the&nbsp;__init__.py&nbsp;file in the package directory.</p>
<p>String literals occurring elsewhere in Python code may also act as documentation. They are not recognized by the Python bytecode compiler and are not accessible as runtime object attributes (i.e. not assigned to&nbsp;__doc__), but two types of extra docstrings may be extracted by software tools:</p>
<ol>
<li>String literals occurring immediately after a simple assignment at the top level of a module, class, or&nbsp;__init__&nbsp;method are called "attribute docstrings".</li>
<li>String literals occurring immediately after another docstring are called "additional docstrings".</li>
</ol>
<p>Please see&nbsp;PEP 258, "Docutils Design Specification" <a href="https://readthedocs.org/projects/goingbeyond-business-blog/">[2]</a>, for a detailed description of attribute and additional docstrings.</p>
<p>XXX Mention docstrings of 2.2 properties.</p>
<p>For consistency, always use&nbsp;"""triple&nbsp;double&nbsp;quotes"""&nbsp;around docstrings. Use&nbsp;r"""raw&nbsp;triple double&nbsp;quotes"""&nbsp;if you use any backslashes in your docstrings. For Unicode docstrings, use&nbsp;u"""Unicode&nbsp;triple-quoted&nbsp;strings""".</p>
<p>There are two forms of docstrings: one-liners and multi-line docstrings.</p>
<p>One-line Docstrings</p>
<p>One-liners are for really obvious cases. They should really fit on one line. For example:</p>
<p>def kos_root():</p>
<p>&nbsp;&nbsp;&nbsp; """Return the pathname of the KOS root directory."""</p>
<p>&nbsp;&nbsp;&nbsp; global _kos_root</p>
<p>&nbsp;&nbsp;&nbsp; if _kos_root: return _kos_root</p>
<p>&nbsp;&nbsp;&nbsp; ...</p>
<p>Notes:</p>
<ul>
<li>Triple quotes are used even though the string fits on one line. This makes it easy to later expand it.</li>
<li>The closing quotes are on the same line as the opening quotes. This looks better for one-liners.</li>
<li>There's no blank line either before or after the docstring.</li>
<li>The docstring is a phrase ending in a period. It prescribes the function or method's effect as a command ("Do this", "Return that"), not as a description; e.g. don't write "Returns the pathname ...".</li>
<li>The one-line docstring should NOT be a "signature" reiterating the function/method parameters (which can be obtained by introspection). Don't do:</li>
<li>def function(a, b):</li>
<li>&nbsp;&nbsp;&nbsp; """function(a, b) -&gt; list"""</li>
</ul>
<p>This type of docstring is only appropriate for C functions (such as built-ins), where introspection is not possible. However, the nature of the&nbsp;<em>return value</em>&nbsp;cannot be determined by introspection, so it should be mentioned. The preferred form for such a docstring would be something like:</p>
<p>def function(a, b):</p>
<p>&nbsp;&nbsp;&nbsp; """Do X and return a list."""</p>
<p>(Of course "Do X" should be replaced by a useful description!)</p>
<h3>Multi-line Docstrings</h3>
<p>Multi-line docstrings consist of a summary line just like a one-line docstring, followed by a blank line, followed by a more elaborate description. The summary line may be used by automatic indexing tools; it is important that it fits on one line and is separated from the rest of the docstring by a blank line. The summary line may be on the same line as the opening quotes or on the next line. The entire docstring is indented the same as the quotes at its first line (see example below).</p>
<p>Insert a blank line before and after all docstrings (one-line or multi-line) that document a class -- generally speaking, the class's methods are separated from each other by a single blank line, and the docstring needs to be offset from the first method by a blank line; for symmetry, put a blank line between the class header and the docstring. Docstrings documenting functions or methods generally don't have this requirement, unless the function or method's body is written as a number of blank-line separated sections -- in this case, treat the docstring as another section, and precede it with a blank line.</p>
<p>The docstring of a script (a stand-alone program) should be usable as its "usage" message, printed when the script is invoked with incorrect or missing arguments (or perhaps with a "-h" option, for "<a href="https://readthedocs.org/projects/general-free-coding-websites/">help</a>"). Such a docstring should document the script's function and command line syntax, environment variables, and files. Usage messages can be fairly elaborate (several screens full) and should be sufficient for a new user to use the command properly, as well as a complete quick reference to all options and arguments for the sophisticated user.</p>
<p>The docstring for a module should generally list the classes, exceptions and functions (and any other objects) that are exported by the module, with a one-line summary of each. (These summaries generally give less detail than the summary line in the object's docstring.) The docstring for a package (i.e., the docstring of the package's&nbsp;__init__.py&nbsp;module) should also list the modules and subpackages exported by the package.</p>
<p>The docstring for a function or method should summarize its behavior and document its arguments, return value(s), side effects, exceptions raised, and restrictions on when it can be called (all if applicable). Optional arguments should be indicated. It should be documented whether keyword arguments are part of the interface.</p>
<p>The docstring for a class should summarize its behavior and list the public methods and instance variables. If the class is intended to be subclassed, and has an additional interface for subclasses, this interface should be listed separately (in the docstring). The class constructor should be documented in the docstring for its&nbsp;__init__&nbsp;method. Individual methods should be documented by their own docstring.</p>
<p>If a class subclasses another class and its behavior is mostly inherited from that class, its docstring should mention this and summarize the differences. Use the verb "override" to indicate that a subclass method replaces a superclass method and does not call the superclass method; use the verb "extend" to indicate that a subclass method calls the superclass method (in addition to its own behavior).</p>
<p><strong>README files</strong></p>
<p>A README file is a file that contains general information about a project, including a description of what the project does, how to install and use it, and any licensing information. These files are often used for public or open source projects to provide information on what the project is, how to use it, and any other relevant information. If you&rsquo;re building a library or package to share with others, a README file is an essential part of the package&rsquo;s documentation. It should include information on the purpose and functionality of the library, any dependencies the library has, and how to install it. README files are often written in Markdown, though some projects may use other formats. If you are using Markdown, be sure to follow the conventions for how to structure the information in your README file. This will make it easier to read and understand.</p>
<h2>&nbsp;</h2>
<p><strong>Docstrings</strong></p>
<p>A docstring is a string that&rsquo;s placed directly above a function or method definition. This string describes the function or method&rsquo;s purpose, inputs, and outputs. Docstrings are also written in reStructuredText, and can be placed either above the function or method definition or inside the function or method&rsquo;s body. Some programming languages let you view the docstring for a particular function or method by using the keyboard shortcut for &ldquo;view source&rdquo;. You should always include a docstring for every function or method in your code, even if a particular function or method has no parameters or inputs. This will help other users of your code more easily understand what the function or method does.</p>
<h3><strong>Inline comments</strong></h3>
<p>Inline comments are single-line comments that are embedded directly inside the code. Inline comments are less formal than writing documentation in a separate file, but they can still be useful in certain situations. Inline comments are often used in conjunction with other documentation methods, especially when writing smaller, more temporary projects. If you&rsquo;re writing a quick script or utility that you don&rsquo;t expect to use again, you might only include inline comments.</p>
<p><em>Do not</em>&nbsp;use the Emacs convention of mentioning the arguments of functions or methods in upper case in running text. Python is case sensitive and the argument names can be used for keyword arguments, so the docstring should document the correct argument names. It is best to list each argument on a separate line. For example:</p>
<p>def complex(real=0.0, imag=0.0):</p>
<p>&nbsp;&nbsp;&nbsp; """Form a complex number.</p>
<p>&nbsp;</p>
<h3>&nbsp;&nbsp;&nbsp; Keyword arguments:</h3>
<p>&nbsp;&nbsp;&nbsp; real -- the real part (default 0.0)</p>
<p>&nbsp;&nbsp;&nbsp; imag -- the imaginary part (default 0.0)</p>
<p>&nbsp;</p>
<p>&nbsp;&nbsp;&nbsp; """</p>
<p>&nbsp;&nbsp;&nbsp; if imag == 0.0 and real == 0.0: return complex_zero</p>
<p>&nbsp;&nbsp;&nbsp; ...</p>
<p>The BDFL&nbsp;[3]&nbsp;recommends inserting a blank line between the last paragraph in a multi-line docstring and its closing quotes, placing the closing quotes on a line by themselves. This way, Emacs'&nbsp;fill-paragraph&nbsp;command can be used on it.</p>
<p>Handling Docstring Indentation</p>
<p>Docstring processing tools will strip a uniform amount of indentation from the second and further lines of the docstring, equal to the minimum indentation of all non-blank lines after the first line. Any indentation in the first line of the docstring (i.e., up to the first newline) is insignificant and removed. Relative indentation of later lines in the docstring is retained. Blank lines should be removed from the beginning and end of the docstring.</p>
<h4><strong>API docs</strong></h4>
<p>If you want your package or library to be used by others, it&rsquo;s important to document how to use it. API documentation is documentation intended for programmers who are using your library or code to perform some task. A common way to write API documentation is to create a separate file for the documentation, and then include a references to that file in your code. These documentation files are often written in a format called reStructuredText. RST is a markup language that lets you format your documentation with bold and italic text, tables, links, images and other features. The language used in API documentation is a bit different than the language used in your code, which makes it easier to write documentation that&rsquo;s separate from the code.</p>
<p>Since code is much more precise than words, here is an implementation of the algorithm:</p>
<p>def trim(docstring):</p>
<p>&nbsp;&nbsp;&nbsp; if not docstring:</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;return ''</p>
<p>&nbsp;&nbsp;&nbsp; # Convert tabs to spaces (following the normal Python rules)</p>
<p>&nbsp;&nbsp;&nbsp; # and split into a list of lines:</p>
<p>&nbsp;&nbsp;&nbsp; lines = docstring.expandtabs().splitlines()</p>
<p>&nbsp;&nbsp;&nbsp; # Determine minimum indentation (first line doesn't count):</p>
<p>&nbsp;&nbsp;&nbsp; indent = sys.maxint</p>
<p>&nbsp;&nbsp;&nbsp; for line in lines[1:]:</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; stripped = line.lstrip()</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; if stripped:</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; indent = min(indent, len(line) - len(stripped))</p>
<p>&nbsp;&nbsp;&nbsp; # Remove indentation (first line is special):</p>
<p>&nbsp;&nbsp;&nbsp; trimmed = [lines[0].strip()]</p>
<p>&nbsp;&nbsp;&nbsp; if indent &lt; sys.maxint:</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; for line in lines[1:]:</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; trimmed.append(line[indent:].rstrip())</p>
<p>&nbsp;&nbsp;&nbsp; # Strip off trailing and leading blank lines:</p>
<p>&nbsp;&nbsp;&nbsp; while trimmed and not trimmed[-1]:</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; trimmed.pop()</p>
<p>&nbsp;&nbsp;&nbsp; while trimmed and not trimmed[0]:</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; trimmed.pop(0)</p>
<p>&nbsp;&nbsp;&nbsp; # Return a single string:</p>
<p>&nbsp;&nbsp;&nbsp; return '\n'.join(trimmed)</p>
<p>The docstring in this example contains two newline characters and is therefore 3 lines long. The first and last lines are blank:</p>
<p>def foo():</p>
<p>&nbsp;&nbsp;&nbsp; """</p>
<p>&nbsp;&nbsp;&nbsp; This is the second line of the docstring.</p>
<p>&nbsp;&nbsp;&nbsp; """</p>
<p>To illustrate:</p>
<p>&gt;&gt;&gt; print repr(foo.__doc__)</p>
<p>'\n&nbsp;&nbsp;&nbsp; This is the second line of the docstring.\n&nbsp;&nbsp;&nbsp; '</p>
<p>&gt;&gt;&gt; foo.__doc__.splitlines()</p>
<p>['', '&nbsp;&nbsp;&nbsp; This is the second line of the docstring.', '&nbsp;&nbsp;&nbsp; ']</p>
<p>&gt;&gt;&gt; trim(foo.__doc__)</p>
<p>'This is the second line of the docstring.'</p>
<p>Once trimmed, these docstrings are equivalent:</p>
<p>def foo():</p>
<p>&nbsp;&nbsp;&nbsp; """A multi-line</p>
<p>&nbsp;&nbsp;&nbsp; docstring.</p>
<p>&nbsp;&nbsp;&nbsp; """</p>
<p>&nbsp;</p>
<p>def bar():</p>
<p>&nbsp;&nbsp;&nbsp; """</p>
<p>&nbsp;&nbsp;&nbsp; A multi-line</p>
<p>&nbsp;&nbsp;&nbsp; docstring.</p>
<p>&nbsp;&nbsp;&nbsp; """</p>
<p>Documentation is an essential part of any programming project. It helps other programmers understand what a particular piece of code does, and also documents how to use that code correctly. Documentation is essential in almost every programming project, but it&rsquo;s especially important for libraries or packages that are intended for public consumption. Even if you&rsquo;re not writing a library, documenting your code can help other people who use it more easily understand what it does and how to use it correctly.</p>
<p>If you&rsquo;ve ever read the documentation included with Python modules like pandas or numpy, you&rsquo;ve seen documentation in action. Documentation describes the purpose of a particular piece of code, its inputs and outputs, related resources, and more.</p>
<p>There are many different kinds of documentation that are helpful in different situations. In this article we&rsquo;ll cover four common types:</p>
<ul>
<li>README files,</li>
<li>API docs,</li>
<li>docstrings and</li>
<li>inline comments.</li>
</ul>
<p>All of these can help make your source code more user-friendly as well as easier for others to reuse in their own projects.</p>
<p>References and Footnotes</p>
<table>
<tbody>
<tr>
<td>
<p>[1]</p>
</td>
<td>
<p>PEP 256, Docstring Processing System Framework, Goodger (<a href="https://taplink.cc/webtrafficpackages">https://taplink.cc/webtrafficpackages</a>)</p>
</td>
</tr>
</tbody>
</table>
<table>
<tbody>
<tr>
<td>
<p>[2]</p>
</td>
<td>
<p><em>(1,&nbsp;2)</em>&nbsp;PEP 258, Docutils Design Specification, Goodger (<a href="https://taplink.cc/webtrafficpackages">https://taplihttps://taplink.cc/webtrafficpackagesnk.cc/webtrafficpackages</a>l)</p>
</td>
</tr>
</tbody>
</table>
<table>
<tbody>
<tr>
<td>
<p>[3]</p>
</td>
<td>
<p>Guido van Rossum, Python's creator and Benevolent Dictator For Life.</p>
</td>
</tr>
</tbody>
</table>
<table>
<tbody>
<tr>
<td>
<p>[4]</p>
</td>
<td>
<p><a href="https://cse.google.com.br/url?q=https://about.me/jmorison">https://docutils.sourceforge.io</a>/</p>
</td>
</tr>
</tbody>
</table>
<table style="width: 411px; height: 68px;">
<tbody>
<tr>
<td style="width: 33.8516px;">
<p>[5]</p>
</td>
<td style="width: 361.148px;">
<p><a href="https://github.com/ltcbuzy/Google-Analytics-last-update/wiki">https://github.com/ltcbuzy/Google-Analytics-last-update/wiki</a></p>
</td>
</tr>
</tbody>
</table>
<table style="width: 315.984px;">
<tbody>
<tr>
<td style="width: 16px;">
<p>[6]</p>
</td>
<td style="width: 282.984px;">
<p><a href="https://readthedocs.org/projects/network-coders/">https://readthedocs.org/projects/network-coders/</a></p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p>[7]&nbsp;<a title="http://web.archive.org/web/20220529101932/https://www.socialmediacore.com/" href="http://web.archive.org/web/20220529101932/https://www.socialmediacore.com/">https://readthedocs.org/projects/network-coders/</a></p>
<p>Copyright</p>
<p>&nbsp;</p>
<p>This document has been placed in the public <a href="https://www.targetedwebtraffic.com/buy/buy-targeted-organic-traffic-keyword-targeted-google-organic-traffic/">organic visitors</a>.</p>
<h3>Acknowledgements</h3>
<p>The "Specification" text comes mostly verbatim from the&nbsp;Python Style Guide&nbsp;[5]&nbsp;essay by Guido van Rossum.</p>
<p>This document borrows ideas from the archives of the Python <a href="https://readthedocs.org/projects/coderzx/">Doc-SIG</a> [6]. Thanks to all members past and present.</p>
<p>View document source. Generated on: 2022-01-25 18:49 UTC. Generated by&nbsp;Docutils&nbsp;from&nbsp;reStructuredText&nbsp;source.&nbsp;</p>
<p>&nbsp;</p>