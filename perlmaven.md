slurp mode - reading a file in one step

in the data.txt file:
Java is Hot

Java is
Hot

$/ is a global variable. This mean if we change $/ in one place of our code, it will change the behavior of Perl in other places of our code. It will impact even third-party modules used in our application. That is certainly not good.
So it is better to localize it:

my $file = 'data.txt';
my $data;
{
    open my $fh, '<', $file or die;
    local $/ = undef;
    $data = <$fh>;
    close $fh;
}
print $data;
 
$data =~ s/Java\s+is\s+Hot/Jabba The Hutt/g;

say '-' x 30;
print $data;

We have 3 changes in this code:

We put the local keyword in front of the assignment to $/. This will make sure the value of $/ returns to whatever it was when the enclosing block ends.
For this we needed an enclosing block, so we added a pair of curly braces around the code-snippet dealing with the file.
The third change is that we had to declare the $data variable outside of the block, or it would go out of scope when the block ends.
Creating a slurp function
In the third iteration of the code, we create a separate function called slurp that will get the name of the file and return the content as a single string. This allows us to hide the code-snippet at the end of the program or even in a separate file. It also makes it reusable, so instead of copying it to other places where we might need the same functionality we can just call the slurp function.

This makes the main body of our code much nicer.

my $file = 'data.txt';
my $data = slurp($file);
 
print $data;
 
$data =~ s/Java\s+is\s+Hot/Jabba The Hutt/g;
say '-' x 30;
 
print $data;
 
sub slurp {
    my $file = shift;
    open my $fh, '<', $file or die;
    local $/ = undef;
    my $cont = <$fh>;
    close $fh;
    return $cont;


