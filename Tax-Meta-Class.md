# Tax Meta Class

## Description

The Tax Meta Class initiate your meta box.

## Usage

`<?php $my_tax_meta =  new Tax_Meta_Class( $args ); ?>`

### Default Usage

	<?php
	//include the main class file
	require_once("Tax-meta-class/Tax-meta-class.php");

	//make sure it is only active in on admin page
	if (is_admin()){
		//prefix of meta keys, optional
		$prefix = 'tm_';

		$args = array(
			'id' => 'my_tax_meta_box',
			'title' => 'My Tax Meta Box',
			'pages' => array('my_taxonomie'),
			'context' => 'normal',
			'fields' => array(),
			'local_images' => false,
			'use_with_theme' => false
		);

	$my_tax_meta =  new Tax_Meta_Class($args);
	?>

## Parameters


**$args**  
(array) (required) Configure your meta box.  
Default: array 
### Possible Arguments

**id**  
(string) Meta box id, unique per meta box  

**title**  
(string) Meta box title  

**pages**  
(array) taxonomy name, accept categories, post_tag and custom taxonomies  

**context**  
(string) (optional) Where the meta box appear  
* advanced  
* normal - Default  
* side  


**fields**  
(array) list of meta fields (can be added by field arrays) ???  

**local_images**  
(boolean) Use local or hosted images (meta box images for add/remove)  

**use_with_theme**  
(boolean|string) Change path if used with theme set to true, false for a plugin or anything else for a custom path (default false).  

### Return Values

**(meta_box)**  
A [Meta Box](Meta Box Object) object.

### Examples

Use with a theme :

	<?php
	//include the main class file
	require_once("Tax-meta-class/Tax-meta-class.php");

	//make sure it is only active in on admin page
	if (is_admin()){
		//prefix of meta keys, optional
		$prefix = 'tm_';

		$args = array(
			'id' => 'my_tax_meta_box',
			'title' => 'My Tax Meta Box',
			'pages' => array('my_taxonomie'),
			'context' => 'normal',
			'fields' => array(),
			'local_images' => false,
			// Will fetch the files in the theme folder			
			'use_with_theme' => get_template_directory_uri() . '/Tax-meta-class'
		);

	$my_tax_meta =  new Tax_Meta_Class($args);
	?>

### Details

Since Tax Meta Class only initiate your meta box, you will need to add fields to your meta box object and close it.
